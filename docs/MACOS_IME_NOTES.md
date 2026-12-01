# macOS Input Method — Hard-Won Registration Notes

Why a third-party IMKit input method does / doesn't appear in
**System Settings → Keyboard → Input Sources**. Written after a long debugging
session on **macOS 26.5 Tahoe**. Read this BEFORE touching signing / bundle id /
Info.plist again — every item below cost real time to discover.

> Lessons here are HISTORY (what broke and why) — the *current* per-app strategy
> selection lives in `TYPING-STRATEGIES.md` + `typing-modes.yml`; app lists
> named below may be stale.

## Đừng để hai self-report của app "bỏ phiếu" chống nhau — 2026-07-28 (issue #31)

Google Sheets trong Chrome: "phải double-click vào ô mới nhập được dữ liệu". Log
(v1.4.17) chỉ ra chuỗi nhân quả đầy đủ:

```
probe(verify) start=1 bs=1 len=1 caret=2 expReplace=2 expAppend=3 regionMatch=no → appended
verify: appended (strike 1/2)
probe(ax·verify) axMatch=no                      ← AX cache của Chromium cũng stale
probe(verify) start=1 bs=1 len=2 caret=2 expReplace=3 expAppend=4 regionMatch=nil → appended
verify: appended twice → marked text for this focus
reprobe t0=appended … axMatch2=yes imkMatch2=yes axLen=2 caret2=2   ← replace ĐÃ vào đúng chỗ
```

Ô đó **hoàn toàn khoẻ** (AX xác nhận), nhưng bị hạ xuống marked text — và **ô Sheets
đang được chọn mà chưa ở chế độ nhập thì bỏ qua marked text**, nên gõ gì cũng mất, tới
khi double-click. Hai phán đoán sai độc lập cộng lại:

1. **`regionMatch=no` được phép lật một caret trung thực.** Luật đó sinh ra vì Lark
   (caret rác hằng số trùng `expectedReplace`), nhưng `HonorTracker` (đòi 2 lần honored ở
   2 offset KHÁC nhau) đã lo ca Lark rồi. Còn `attributedSubstring` của Chromium thì
   **stale ngay sau `insertText`** — mismatch ở đó nghĩa là "read-back trễ", không phải
   "replace thất bại". Nay: caret == expectedReplace **và** region không khớp ⇒
   `.inconclusive` (hai self-report đánh nhau thì học được gì?), để AX phân xử.
2. **Cửa sổ "caret nói dối" đo từ sai mốc.** Trước đo từ `start`; đúng ra phải đo từ
   `expectedReplace`: replace để caret ở `expectedReplace`, append để ở
   `start+bs+len` (xa hơn về PHẢI) ⇒ mọi caret **bên trái `expectedReplace`** không thể
   là append, nó là báo cáo stale. Sheets trả caret=2 cho expReplace=3 (trễ đúng một
   edit) — trước bị coi là append, nay là inconclusive. Cửa sổ vẫn hẹp (`maxCaretLag=4`)
   nên caret rác hằng số của Lark (1 so với 30) vẫn là bằng chứng thật và vẫn bị hạ.

Nguyên tắc rút ra: **`.appended` chỉ được kết luận khi có ≥2 tín hiệu ĐỘC LẬP đồng ý**,
hoặc khi AX (ground truth) nói vậy. Một self-report đơn lẻ trái với self-report khác của
cùng app là "không biết", không phải "thất bại" — hạ mode oan tốn của người dùng nhiều
hơn là chờ thêm một probe.

## Ô mật khẩu: `IsSecureEventInputEnabled()` KHÔNG đủ — 2026-07-27

Field report: "điền password thấy nó inject thêm 1-2 ký tự".

`IsSecureEventInputEnabled()` chỉ đúng với app **tự bật secure input**: login window,
Keychain Access, `sudo` trong terminal, `NSSecureTextField` native. Một
`<input type="password">` trên web **KHÔNG** bật nó. Nên trước 1.4.19 engine vẫn compose
bình thường trong form đăng nhập của browser, và:

- chiến lược `.emptyReset` (omnibox browser + Office) chèn **U+202F** để huỷ inline
  autocomplete rồi backspace xoá đi — nếu ô password có JS handler nuốt/đổi thứ tự thì
  ký tự đó **sống sót** = đúng "1 ký tự lạ";
- `.selection` bấm Shift+← rồi ghi đè — trong ô password là ăn/thêm ký tự;
- và ô password rơi vào `.emptyReset` dễ hơn tưởng: per-field detector không đọc được
  cây AX (Gecko, hoặc Chromium chưa build tree) thì mặc định là *selection*.

**Tín hiệu đúng: subrole `AXSecureTextField`** (AppKit `NSSecureTextField` và mapping của
WebKit/Chromium cho password input đều dùng nó) → `SecureFieldDetector`. Hai đường bàn
phím đều passthrough hoàn toàn khi thấy nó, engine reset, không emit gì.

Ba chi tiết phải giữ:
1. **Chỉ subrole khớp CHÍNH XÁC mới tính secure.** Subrole thiếu/không đọc được phải coi
   là *không* secure — false positive là im lặng tắt gõ tiếng Việt ở mọi nơi.
2. **Không post health probe (F20) khi ô password đang focus.** Dưới secure input tap
   không nhận event, nên marker mình post không được chính mình nuốt → nó rơi vào app
   đang focus. Và watchdog phải **không** tính đó là probe miss, kẻo báo "stale grant"
   oan rồi tear down tap đang lành.
3. Probe post cả **keyUp** (trước chỉ có keyDown → phím logic bị giữ ở app theo dõi
   key state).

Cache: TTL 300ms + invalidate khi `activateServer` (đổi ô/đổi app). Ký tự ĐẦU của
password mà đọc trễ thì vô hại — engine chỉ ghi lại text từ phím thứ hai của âm tiết.

## Khoá secure input MỒ CÔI: process chết không nhả — 2026-08-18 (field case Lark)

Lark bật secure input (ô mật khẩu) rồi bị quit → `ps -p <pid>` trống nhưng
`ioreg` vẫn báo PID đó giữ `kCGSSessionSecureInputPID` — record kẹt theo PHIÊN,
`pkill` thêm gì cũng vô ích, mọi IME bên thứ ba vô hiệu. Bình thường macOS tự
dọn khi process chết; ca này là bookkeeping của WindowServer kẹt lại.

Gỡ, theo thứ tự rẻ → chắc:
1. **Khoá màn hình (⌃⌘Q) rồi mở lại** — FIELD-VERIFIED 18/08: loginwindow chiếm
   secure input lúc lock rồi nhả khi unlock, ghi đè record mồ côi. Đây là hint
   icon Vᵀ⃠ hiện khi `Holder.alive == false`.
2. Đăng xuất / đăng nhập lại — chắc chắn 100%.

Không chặn trước được: secure input là nguyên thủy bảo mật của OS, không có API
cho app thứ ba từ chối/nhả hộ (cố tình — nhả hộ được thì malware cũng làm được).
Fix gốc thuộc về app giữ khoá (lớp bug Electron: Enable không Disable khi thoát).

## 1Password sau sleep giữ Secure Input — 2026-09-09 (EVKey/OpenKey/VietTelex cùng chết)

Triệu chứng (Facebook, lặp lại trên EVKey #30 / OpenKey #179 / 1Password
Community #25014–#25015): mở máy từ sleep, **nếu 1Password đang mở** thì không
gõ được Telex ở mọi app. Quit 1Password → gõ lại được. Đổi sang EVKey/OpenKey
cũng chết y hệt — không phải bug Telex, không phải conflict keymap.

Chuỗi nhân quả:

1. 1Password bật `EnableSecureEventInput` khi hiện ô mật khẩu (khoá vault lúc
   sleep: setting "Lock when device locks or sleeps").
2. Sau wake, ô mật khẩu của 1Password **vẫn highlighted** dù app khác đang
   focus — 1Password không gọi `DisableSecureEventInput` (TN2150: process tự
   Enable thì phải tự Disable cả khi mất focus; Cocoa `NSSecureTextField` thì
   hệ thống lo hộ, custom field thì không).
3. macOS vô hiệu **mọi IME bên thứ ba** khi SI active; `CGEventTap` cũng không
   nhận phím. Apple Simple Telex (first-party) thường vẫn chọn được.
4. `ioreg -l | grep kCGSSessionSecureInputPID` hay **báo nhầm `loginwindow`**
   — không tin PID đó là thủ phạm thật. Quit 1Password vẫn nhả khoá dù ioreg
   không ghi tên nó.

Gỡ, rẻ → chắc:

1. Click vào cửa sổ 1Password rồi click ra (focus/unfocus) — Community-verified.
2. Unlock 1Password, hoặc Quit 1Password.
3. Khoá màn hình (⌃⌘Q) rồi mở lại — ghi đè record; đôi khi **làm nặng hơn**
   đúng reproduction của #25015.
4. Đăng xuất / đăng nhập.

Không có bộ gõ bên thứ ba nào "không xung đột": Input Monitoring **không**
bypass SI trên Ventura+ (OpenKey #179 xác nhận). VietTelex chỉ làm được: hiện
icon `Vᵀ⃠` ngay lúc wake, gọi đúng tên 1Password kể cả khi ioreg ghi
loginwindow, và reselect IME khi SI tắt (quit 1Password). `preferredHolderName`
ưu tiên `proc_name` khi PID là loginwindow — `localizedName` bản Việt
("Cửa sổ đăng nhập") từng làm hint rơi xuống "tắt Secure Keyboard Entry của
Terminal" dù banner vẫn ghi loginwindow.

Menu user-facing **không** hiện chữ `loginwindow` / PID (field 18/09/2026: banner
"Disabled: Secure entry — loginwindow (PID 591)" không ai hiểu). Headline nói
triệu chứng ("Không gõ được tiếng Việt sau khi ngủ"), hint nói cách gỡ, nút
**Khoá màn hình ngay** gọi `SACLockScreenImmediate` — post ⌃⌘Q lúc SI đang bật
bị nuốt. Icon ẩn khi `CGSSessionScreenIsLocked` (loginwindow giữ SI lúc khoá
là đúng, không phải kẹt). PID vẫn ở tooltip + unified log để grep. KHÔNG tự
khoá hộ khi nghi 1Password (⌃⌘Q đôi khi làm nặng hơn, #25015).

Không có API nhả SI hộ. Fix gốc là 1Password
phải `DisableSecureEventInput` khi mất focus / sau wake — họ claim đã vá ở
18.12.26 ("keep Secure Input enabled longer than intended") nhưng field 07–09
2026 vẫn còn.

Giảm tần suất phía user: tắt **Lock when device locks or sleeps** trong
1Password (đánh đổi bảo mật), hoặc cập nhật 1Password.

## "Quyền Trợ năng bị kẹt": nguyên nhân thật và cách sửa dứt điểm — 2026-07-27

**Cơ chế.** Grant Accessibility nằm ở TCC.db hệ thống, mỗi dòng gồm bundle id + một
blob **`csreq`** — chính Designated Requirement của app lúc được cấp. Khi app xin event
tap, tccd đối chiếu chữ ký của tiến trình với `csreq` đó. Còn cái tick trong System
Settings thì **chỉ vẽ theo bundle id/path**, không verify lại `csreq`. Vì vậy trạng thái
"tick vẫn bật mà bị từ chối" là hoàn toàn có thật và người dùng không thể nhìn ra.

**`AXIsProcessTrusted()` KHÔNG đáng tin trong trạng thái này** — nó vẫn trả `true`
(Apple forums 758554: `tapCreate` trả NULL trong khi AX nói trusted). Dùng preflight
đúng quyền thay thế (DTS khuyến nghị, forums 727984):
`CGPreflightPostEventAccess()` / `CGPreflightListenEventAccess()`. Dấu vân tay của
trạng thái kẹt: `AXIsProcessTrusted() == true && CGPreflightPostEventAccess() == false`.

**Nguyên nhân xếp theo xác suất:**
1. Dòng TCC được tạo bởi một build **không phải** Developer ID của mình (ad-hoc/Xcode/
   XCTest host): `csreq` khi đó ghim cdhash hoặc leaf cert → mọi bản ký đúng sau này đều
   trượt, vĩnh viễn. `project.yml` build ad-hoc, nên `requestIfNeeded()` từ 27/07 **từ
   chối prompt** nếu team ≠ team ký của mình (`Accessibility.isOurSignedBuild`; upstream 84T567KMYD, fork CT94G6J3TH).
2. **Thay bundle khi tiến trình còn chạy**: inode cũ bị unlink, tiến trình đang chạy
   trượt validation. Apple ("Updating Mac Software", Quinn forums 703188) yêu cầu quit
   trước rồi swap. `SelfUpdater` nay `stopForUpdate()` (tháo tap) TRƯỚC `replaceItemAt`.
3. **Merge residue phá code seal.** Installer của `.pkg` **merge** payload: file bản cũ
   mà bản mới bỏ đi vẫn nằm lại → seal hỏng → tccd từ chối. `SelfUpdater` vốn dùng
   `replaceItemAt` (atomic, không merge); từ 27/07 `.pkg` có **preinstall** xoá bundle cũ
   để có cùng bảo đảm đó.
4. Bug tccd/Settings (macOS 13+), và trên Sequoia: tiến trình `LSBackgroundOnly` bị từ
   chối tap dù có grant (forums 758554) — VietTelex dùng `LSUIElement`/accessory nên
   **không** thuộc ca này (đã kiểm 27/07).

**Cách sửa trong app (thay 4 bước làm tay).** `tccutil reset Accessibility <bundle-id>`
xoá đúng dòng của mình → prompt lại sẽ ghi dòng MỚI theo chữ ký hiện tại; đây chính là
hiệu ứng của nút `−` rồi `+`, làm bằng code. Không cần root để reset **chính mình**, và
nó chỉ có thể XOÁ quyền, không bao giờ cấp. Quinn (forums 696174) cảnh báo Apple có thể
siết `tccutil` nếu app lạm dụng để nag người dùng ⇒ **chỉ chạy khi người dùng bấm nút**,
không bao giờ tự động/định kỳ. Prompt lại phải phát từ **chính tiến trình này** (nó là
code identity đang xin), nên không được `exit` trước khi prompt.

Không có tác dụng: kill tccd (respawn, không sửa csreq), sửa TCC.db trực tiếp (SIP),
`lsregister -kill` (đó là chuyện LaunchServices, không phải TCC).

**Các app khác ship gì:** espanso (#2562) và Karabiner: hướng dẫn làm tay; Hammerspoon
FAQ: `tccutil reset All org.hammerspoon.Hammerspoon`; BetterTouchTool: khuyên remove/
re-add. **Không ai tự động hoá im lặng** — state of the art là *phát hiện + một nút
reset & xin lại*, đúng cái VietTelex làm từ 1.4.18.

**Checklist phòng ngừa (mỗi release):** DR phải identity-based (bundle id + team OU,
không cdhash) — `make-release.sh` **fail build** nếu DR lệch; grant đầu tiên chỉ được
tạo từ bản notarized; quit/tháo tap trước khi swap bundle; pkg xoá bundle cũ; tap owner
không được `LSBackgroundOnly`; sau update tự kiểm bằng preflight + tapCreate.

### Nút "Sửa tự động" xoá quyền rồi không xin lại — 2026-10-05

Ca thật trên VTX 1.6.27 (macOS 27.0.1), bundle không đổi từ 30/09, tiến trình chạy liền
từ 03/10. 10:59:16 probe sức khoẻ hụt ×2 → tap bị tháo và menu hiện "Quyền trợ năng bị
kẹt". Người dùng bấm "Sửa tự động" ba lần; tccd ghi `TCCDEvent type=Delete
service=kTCCServiceAccessibility` lúc 10:59:34 và **không có prompt nào hiện ra**. VTX
biến khỏi danh sách Trợ năng, không còn gì để tick.

Hai lỗi chồng nhau, đều ở `Accessibility.requestIfNeeded()`:

1. `isOurSignedBuild` so team với `84T567KMYD` — team của **upstream**, theo commit
   cherry-pick về. Fork ký bằng `CT94G6J3TH` nên guard luôn trượt, prompt luôn bị bỏ.
2. Sau `tccutil reset`, tiến trình đang chạy **vẫn** trả `AXIsProcessTrusted() == true`,
   và cả `CGPreflightPostEventAccess()` lẫn `CGPreflightListenEventAccess()` cũng `true`
   — đo liên tục 10:59:34 → 11:03:15, trong lúc WindowServer log `Sender lacks privileges
   to install non-process event taps` cho mỗi lần `tapCreate`. Vậy early-return "đã
   trusted" nuốt prompt, và dấu vân tay `trusted && !canPost` ở trên **không** bắt được
   trạng thái "dòng TCC vừa bị xoá". Chỉ `tapCreate` trả NULL là tín hiệu thật.

Sửa: guard dùng team của fork; đường repair gọi `requestIfNeeded(afterReset: true)` để
bỏ qua early-return. Gỡ tay khi đã lỡ kẹt: Trợ năng → `+` → ⌘⇧G →
`~/Library/Input Methods/VTX.app`.

**Cấp lại quyền không cứu được tiến trình đang chạy.** Sau khi thêm tay lại (tccd
`Modify` 11:04:44 và 11:05:11), PID cũ vẫn bị `Sender lacks privileges` lúc 11:05:12.
Kill tiến trình, IMKit tự bật bản mới, `CGGetEventTapList` thấy tap của PID mới ngay.
(Còn một `Modify` nữa lúc 11:05:13 nên chưa loại hẳn khả năng công tắc đang tắt đúng
giây đó — nhưng khởi động lại là bước chắc chắn.)

**Cái gì làm probe hụt lúc 10:59:16.** RustDesk client (PID 56402) khởi động 10:58:33 và
cài một session tap head-insert, mask rộng gồm phím — 43 giây trước khi probe hụt ×2.
Tap cài sau đứng TRƯỚC tap của VTX, nên nếu nó nuốt phím (chế độ bắt bàn phím cho phiên
remote) thì marker F20 không bao giờ tới callback của mình. Đây là tương quan thời gian,
**chưa chứng minh nhân quả**: không có lần `tapCreate` nào giữa 10:59:16 và lúc reset, và
sau khi VTX khởi động lại tap của nó lại đứng trước RustDesk nên không tái hiện được. Bằng chứng thêm: log focus của WindowServer cho thấy RustDesk là app frontmost liên tục 10:58:33.9 → 10:59:17.4, tức trùm đúng cả hai nhịp probe hụt.

Sửa kèm: probe hụt ×2 không còn tự đặt `trustLooksStale`. Trước đó một tap bị che/wedge
được báo thành "quyền kẹt sau khi cập nhật" và mời xoá một grant có thể vẫn tốt. Giờ
menu hiện "Tap paused — click to retry"; chỉ `tapCreate` trả NULL mới gắn nhãn kẹt. Ca
gỡ quyền bằng `−` (22/07) vẫn được bắt, muộn hơn một lần thử lại.

Sửa tiếp cùng ngày: probe không gửi và không tính hụt khi app frontmost thuộc
`ClientPolicy.isRemoteDesktop` (cùng danh sách passthrough đã có sẵn RustDesk từ đợt
gonhanh-learnings — passthrough đó chỉ che đường gõ, watchdog chưa hề biết tới). Người
dùng xác nhận đúng lúc đó đang mở RustDesk. Một app nuốt phím KHÔNG nằm trong danh sách
vẫn gây vòng tháo tap → nghỉ 60s → tạo lại.

## Debug logging KHÔNG được nằm trên hot path — 2026-07-27

`reprobeDeferred` (experiment log-only) chạy **đồng bộ trong `handle()`** ở phím ngay
sau mỗi lần replace, và gọi 2 lần `AXTextEdit` — mỗi call có thể block tới **50ms**
messaging timeout. Cộng thêm `probe(shadow)` chạy mỗi lần replace (tức mỗi phím có
dấu) với 1 IMK read-back + 1 AX read nữa.

Hệ quả: **cứ tester nào bật "Nhật ký gỡ lỗi" là thấy gõ dấu bị chậm** — rồi báo lỗi
latency, trong khi bản build bình thường (log tắt) không hề chậm (0.138 µs/phím).
Đúng cái bẫy Heisenberg: dụng cụ đo làm sai kết quả đo. Report issue #28
(meichengg, VNI trên Raycast).

Từ 27/07: AX read của reprobe chạy trên `axProbeQueue` (async, log từ đó — verdict
vốn không bao giờ được dùng), và shadow probe bị throttle 1 lần/giây. Quy tắc chung:
**mọi thứ chỉ để chẩn đoán phải chạy ngoài `handle()`**, hoặc bị lấy mẫu, không bao
giờ mỗi phím.

## Caret self-report có thể ở TOẠ ĐỘ KHÁC (Jira/ProseMirror) — 2026-07-27

Probe in-place phân loại app bằng caret sau khi replace: honored = `start+len`,
appended = `start+bs+len`. **Cả hai đều ≥ `start`.** Log tester (v1.4.12, Jira trong
Chrome, ô "Create bug"):

```
probe(verify) start=1339 bs=1 len=1 caret=1338 expReplace=1340 expAppend=1341 regionMatch=nil → appended
verify: appended (strike 1/2)
probe(verify) start=1339 … caret=1338 … → appended
verify: appended twice → marked text for this focus
…
probe(verify) start=2 bs=1 len=1 caret=0 expReplace=3 expAppend=4 regionMatch=no → appended
probe(ax·verify) axMatch=yes        ← AX nói replace ĐÃ vào đúng chỗ
```

Caret **thấp hơn cả anchor** → không thể là kết quả của replace *hay* append. Đây là
ProseMirror trả về position trong document model của nó (lệch vài đơn vị vì node
boundary), hoặc caret đọc được là bản cũ chưa cập nhật. Nhưng verdict cũ gom hết vào
`appended` → 2 strike → **hạ field xuống marked text GIỮA TỪ** (`engine.reset()`), và
đó chính là cái người dùng thấy: chữ bị "tự bôi đen rồi xoá", ra `cậcâ`.

**Luật hiện tại:** caret nằm sau anchor tối đa `maxCaretLag = 4` đơn vị ⇒
`.inconclusive` — không strike, không promote, probe lại lần sau (AX async vẫn có thể
kết luận). Cửa sổ hẹp có chủ ý: caret rác HẰNG SỐ (Lark luôn trả 1) khi gõ giữa ô sẽ
cách anchor rất xa nên vẫn là `.appended` và vẫn bị hạ sau 2 strike như cũ. Bounded:
4 lần inconclusive liên tiếp trong một focus thì vẫn hạ xuống marked text — không
biết gì cũng không được phép kéo dài mãi.

## The working recipe (do all of these; they are AND, not OR)

1. **Notarize + staple.** macOS 26 silently refuses to register an un-notarized
   input method — no log, survives logout. Proven with a control: a notarized
   third-party input method in the same `~/Library/Input Methods` registered on
   the first logout; our identical-but-unnotarized builds never did.
   `spctl -a -t exec <app>` must say **accepted** (Notarized), not "rejected
   (Unnotarized)". Sign Developer ID Application + hardened runtime, then
   `notarytool submit --wait` + `stapler staple`. See `Scripts/notarize-install.sh`.

2. **Bundle id must contain `inputmethod` as a segment.** e.g.
   `com.viettelex.inputmethod.telex`. `com.viettelex.ime` did NOT register.
   (Apple's own use `com.apple.inputmethod.*`.)
   The input-mode id must be the bundle id + a suffix
   (`com.viettelex.inputmethod.telex.vi`).

3. **`InputMethodServerControllerClass` in Info.plist must match the REAL ObjC
   class name.** This was the single nastiest bug. The Swift class had
   `@objc(TelexInputController)`, which registered it in the ObjC runtime as bare
   `TelexInputController`, but Info.plist declared `VietTelex.TelexInputController`.
   `NSClassFromString("VietTelex.TelexInputController")` → nil → IMK can't
   instantiate the controller → macOS never registers the input method.
   **Fix:** no explicit `@objc(name)` on the controller class. A Swift class that
   subclasses `IMKInputController` is auto-exposed as `Module.Class`
   (mangled `_TtC9VietTelex20TelexInputController`), which is exactly what
   `NSClassFromString("VietTelex.TelexInputController")` resolves. Verify with:
   `otool -ov <binary> | grep TelexInputController` → must show `_TtC9VietTelex...`,
   NOT bare `TelexInputController`.

4. **Bundle ids get POISONED — use a FRESH id after any broken install.**
   Installing a bundle id even once while it is invalid (unsigned / sandboxed /
   wrong class) caches a negative verdict for that id. After fixing everything,
   that same id STILL never registers (`TISRegisterInputSource` → noErr but the
   source is never enumerated, even after logout). We burned
   `com.viettelex.inputmethod` and `com.viettelex.ime` this way. The moment we
   used a brand-new id (`com.viettelex.inputmethod.telex`) with all the fixes, it
   registered. **Corollary: always notarize + fix BEFORE the first install of any
   id, so you never poison the id you intend to ship.**

5. Install to **`~/Library/Input Methods`** (user-owned, no sudo). `/Library`
   needs root:wheel ownership; a hand-copied bundle there is owned wrong and gets
   skipped.

6. **Sandbox OFF for the dev / Developer ID build.** Sandbox without a provisioning
   profile blocks registration; `get-task-allow` is rejected by notarization.
   Sandbox belongs ONLY to the MAS build (`VietTelex-MAS.entitlements`), signed
   Apple Distribution + a provisioning profile at submission.

## Things that are NOT the cause (ruled out — don't chase these again)

- **`Contents/CodeResources`** as a real file: that is the **stapled notarization
  ticket** (magic bytes `s8ch`), normal for a stapled app. Apps distributed without
  stapling lack it. Harmless.
- **`com.apple.provenance` / `com.apple.macl` xattrs**: kernel-managed, can't be
  stripped, present on other input methods too. Irrelevant.
- **MDM / config profiles**: none restrict input methods here.
- **Location `/Library` vs `~/Library`**: both work if ownership is right.
- **Missing localization (lproj / InfoPlist.strings)**: only affects the display
  name, not whether it enumerates.
- **A new Sequoia/Tahoe "approval" gate for IMEs**: does not exist (that's for
  DriverKit extensions, not input methods).

## Display name in the picker (not the raw id)

Once registered, the picker showed the raw id `com.viettelex.inputmethod.telex.vi`
instead of a readable name. The picker name comes from **`InfoPlist.strings` in an
`.lproj`**, keyed by the input-source id — NOT from
`tsInputModeAlternateMenuTitleStringKey` (that key only names the menu-bar item).

Fix: `App/Resources/{en,vi}.lproj/InfoPlist.strings` (bundled via `project.yml`):

```
"CFBundleName" = "VTX";
"com.vtx.inputmethod.telex"    = "VTX";
"com.vtx.inputmethod.telex.vi" = "VTX";
```

Changing the name needs a re-notarize + refresh, because the name is cached with the
registration — and it is cached in **more than one place**. Renaming the fork
(2026-08-13) fixed System Settings and the menu bar while the ⌃Space switcher HUD
kept printing the raw id for another half hour, which looked like a packaging bug and
was not:

| Surface | Drawn by | Refresh with |
|---|---|---|
| Menu-bar item + its menu | `TextInputMenuAgent` | `killall TextInputMenuAgent` |
| ⌃Space switcher HUD | `TextInputSwitcher` | `killall TextInputSwitcher` |
| System Settings → Input Sources | reads TIS directly | nothing |

`Scripts/dev-install.sh` bounces both. If a surface still shows the raw id after
that, it is registration-level and needs the logout/login.

Verify what macOS actually resolved, before blaming the bundle:

```bash
plutil -p ~/Library/Input\ Methods/VTX.app/Contents/Resources/en.lproj/InfoPlist.strings
```

## An input method cannot choose its keyboard layout — 2026-08-13

An IMKit input method owns NO keyboard layout. macOS keeps whichever ASCII layout was
selected before the switch and translates key events with it, so the SAME input method
composes on a different keyboard depending on where the user switched FROM:

```
ABC     → VietTelex   ⇒ TISCopyCurrentKeyboardLayoutInputSource = …keylayout.ABC
Colemak → VietTelex   ⇒ TISCopyCurrentKeyboardLayoutInputSource = …keylayout.Colemak
```

For anyone not on QWERTY that is a coin flip, and it is the whole reason users report
"I have to switch to ABC first, then to the IME, before it types right".

**Two documented-looking ways to fix it. Both are dead. Do not retry them on a hunch —
retry them only with the readback below as proof.**

1. `TISSetInputMethodKeyboardLayoutOverride` — reads exactly like the intended API.
   On macOS 26 it is inert: returns `noErr`, then the value is discarded. Measured
   from inside the input-method process, at `activateServer`, while selected:

   ```
   layout-override com.apple.keylayout.ABC: ok stored=(none) live=…Colemak
   ```

   `stored` is `TISCopyInputMethodKeyboardLayoutOverride` read back immediately after
   the successful set. **`noErr` from this call proves nothing** — always read back.

2. Selection bounce — select the wanted layout, then re-select ourselves, automating
   the workaround users find by hand. Both selections return `noErr`; the layout does
   not move:

   ```
   layout-override …ABC: bounce …Colemak→…Colemak (0,0)
   ```

   macOS appears to restore the layout an input method was last *entered* with, so
   leaving and re-entering reinstates the binding you were trying to replace.

**What works: translate the keycode yourself.** `KeyboardLayoutTranslator` resolves the
pinned layout once (via `UCKeyTranslate` over its `uchr` data) into a
128 × {plain, shift} ASCII table; `TelexInputController` and `TerminalTap` both take
the character from there instead of from the event.

The cost is that macOS's own translation is then wrong wherever a key passes through
untouched, so those paths must insert the character themselves and swallow the key:
word boundaries, the edge-tap passthrough, and the tap's two native fast paths. Fence
it — the translator is nil, and every path is byte-for-byte the old one, unless a
layout is pinned AND macOS is on a different one. The new code can then only run where
typing was already broken.

Wire it into **both** input paths. The IMK controller alone is not enough: apps in tap
mode (`tap-defer` in DebugLog — Lark, Electron apps, terminals) never reach it, which
is exactly how a "fixed" build still reproduced the bug.

The table is written on main (`activateServer`, Settings) and read on the event-tap
thread, so it is lock-guarded like AppState's other hot-path caches.

### …and character translation does NOT fix ⌘/⌃/⌥ chords — 2026-08-13

A pinned layout fixed *typing* and left shortcuts wrong: with QWERTY pinned while macOS
sat on Colemak, ⌘ on the physical R key opened Chrome's **print** dialog — Colemak calls
that key P. Reported as "gõ phím thì không sao, kết hợp phím thì bị".

A chord never reaches our engine. IMK does not route ⌘-combos to the controller, and
the tap deliberately passes them through; the *app* resolves the chord itself, from the
keycode, through macOS's live layout. So there is no character for us to substitute.

The fix is a change of **address**, not of character: hand the app the keycode that the
LIVE layout resolves to the character the PINNED layout has on the physical key —
`live.keyCode(forASCII: pinned.ascii(keyCode:))`, i.e. the pinned table composed with an
inverted live table (`KeyboardLayoutOverride.ChordRemap`). Rewriting
`.keyboardEventKeycode` on the session tap is what every keycode remapper does and the
app resolves the new code normally.

One site is enough, and it must be the tap: the modifier branch in `TerminalTap.handle`
runs for **all** apps, before the tap-mode gate, and being `headInsertEventTap` its
rewrite is also what the IMK controller later sees. Fenced by the same nil check as the
typing path, so an unpinned user pays one lock-guarded read on chords only.

Not repaired when the live layout has no `uchr` data to invert (old `KCHR` resources) —
logged as `live layout … not invertible`. Non-ASCII keys (⌫, arrows, F-keys) have no
entry in the table and are never touched.

### …and the keycode is only HALF the chord — 2026-08-31

The address fix above shipped incomplete for two weeks. Field report: on the pinned
Colemak DH-Việt, ⌘C **pasted**, ⌘X printed, ⌘Z bolded — while ⌘A and ⌘W were fine.

A keyDown carries **two** representations of the key, and the window server resolved the
second one from the ORIGINAL keycode before the tap ever ran:

- `.keyboardEventKeycode` — what `remapChordKeyCode` rewrote.
- the unicode payload (`keyboardGetUnicodeString`) — untouched, and the thing
  `NSEvent.characters` / `charactersIgnoringModifiers` is built from, which is how
  AppKit matches ⌘ key equivalents.

Measured on a downstream listen-only tap (`.cgSessionEventTap` + `.tailAppendEventTap`,
which sees events AFTER our `.headInsertEventTap`), pinned DH-Việt / live ABC:

```
⌘ kc=0  app-sees(ABC)='a'  payload='a'   ⌘A  → correct
⌘ kc=8  app-sees(ABC)='c'  payload='v'   ⌘C  → PASTES
⌘ kc=9  app-sees(ABC)='v'  payload='x'   ⌘V  → cuts
⌘ kc=7  app-sees(ABC)='x'  payload='p'   ⌘X  → prints
```

**A chord that "works" proves nothing** unless its key sits in the SAME place on both
layouts. ⌘A (kc 0) and ⌘W (kc 13) are identical on ABC and DH-Việt, so their two halves
agreed by accident and the bug read as "một số phím tắt không bấm được" instead of
"the remap is half-applied". 18 of the 20 common letter chords were wrong.

Fix: `remapChordKeyCode` now writes the payload too — `substitute` returns the wanted
ASCII alongside the keycode so the two can never drift apart again.

That downstream tap is also the diagnostic to reach for first here: it prints exactly
what the app receives, so "keycode right, payload wrong" is one run away instead of a
guess. Reading only our own logs would never have shown it — VTX logged
`layout-override … remapping` and was, as far as it knew, doing its job.

### …and a rewritten chord DOES NOT ACT — RESOLVED same day, see next section (2026-08-31)

With both halves above repaired — keycode AND payload rewritten, keyDown AND keyUp — a
⌘ chord that the remap **touches** still does nothing in the app. A chord it leaves
alone works. That is the whole rule, and it is app-independent (Claude Desktop, Chrome,
TextEdit alike):

| chord | rewrite | result |
|---|---|---|
| ⌘A (kc 0→0), ⌘W (13→13) | none | works |
| ⌘C (9→8), ⌘V (7→9), ⌘R (8→15) | yes | **nothing happens** |

Measured with a downstream listen-only tap and an `NSEvent` global monitor: `keyCode`,
`characters`, `charactersIgnoringModifiers`, `flags`, autorepeat, keyboard type and
event-source fields are ALL indistinguishable from a genuine ⌘C — which copies fine in
the same app, same window, same selection. So the defect is NOT in the content of the
event, and no further field-level comparison will find it.

One observation suggests an *external* head-inserted tap performing the identical
kc9→kc8 rewrite DOES copy, i.e. the problem may be specific to the rewrite coming from
the active input method's own process. It is recorded as UNCONFIRMED: two replication
attempts were both invalidated by defects in the test harness (a keyUp that escaped the
⌘ filter once the modifier was released first; a `.defaultTap` that macOS disabled and
the harness never re-enabled, so it died silently and read as "no events"). **A
`.defaultTap` used for diagnosis MUST handle `tapDisabledByTimeout`/`ByUserInput`** or it
will lie by omission.

**Posting a replacement instead of editing was tried and FAILS identically** (same day):
swallow the physical chord, build a fresh `CGEvent` on a private source with the target
keycode, copy the flags, set the unicode payload, post it to `.cgSessionEventTap`. The
app does not act on that either. So the defect survives a completely different delivery
mechanism, which argues the trigger is not the event object at all. Reverted — swallowing
shortcuts is strictly riskier than editing them, for no gain.

Full investigation record — every case tried, what is ruled out with evidence, what is
still unconfirmed, and the harness traps that produced two false negatives:
`plans/reports/debug-260831-1002-chord-remap-khong-tac-dung.md`.

**Workaround that works today**: install the pinned layout as a real input source and
select it once, so macOS's live layout IS the pinned one. `apply()` then returns early
(`off (live=…)`) and never rewrites a chord. Typing stays correct because the OS is now
on that layout itself; Vietnamese still comes from the IME above it. Note this MOVES the
defect to the other input mode — whichever mode pins something different from the live
layout is now the one that remaps — so pin both modes to the same layout.

### …root cause found: `keyboardSetUnicodeString(length 1)` poisons key-equivalent matching — 2026-08-31

Found by driving the whole reproduction synthetically (System Events `keystroke` as the
key source — its chords DO act, unlike bare `CGEventPost` chords built by hand — plus a
minimal AppKit app whose menu logs which key equivalent actually FIRED, and a
tail-append listen tap for what goes downstream). That probe app is the instrument that
cracked it: clipboard-based measurement cannot distinguish "chord ignored" from "chord
fired an invisible action", and `sendEvent` logging proved delivery while the menu log
proved (non-)matching. The full matrix, all on macOS 26, all fields byte-identical
downstream unless noted:

| what reaches the app | how it was made | menu equivalent |
|---|---|---|
| kc8 'c' ⌘, untouched | SysEvents keystroke | **fires** |
| kc8 'c' ⌘, keycode+payload rewritten in a tap | VTX's tap — or an EXTERNAL tap | **dead** |
| kc0 'a'→payload-only rewrite to 'c' | external tap | **dead** |
| kc0→kc8, keycode only, payload left | external tap | **fires** (payload re-derived!) |
| fresh event, keycode 8, no payload set | returned from external tap | **fires** |
| kc0→kc8 + `keyboardSetUnicodeString(length 0)` (CLEAR) | external tap, and VTX itself | **fires** |

So THREE prior conclusions fall at once:

- "The event content is identical, so content is ruled out" — false. The poison is
  invisible to every reader: after a length-1 `keyboardSetUnicodeString`,
  `characters` / `charactersIgnoringModifiers` read back perfectly, but AppKit's
  key-equivalent matcher no longer matches the event against ANY menu item. Whatever
  the matcher consults is written by that call and is not exposed to read back.
- "An external tap doing the same rewrite works, so it's about the IME's process" —
  false. The one supporting observation was made with VTX in Telex mode, where
  delivering a well-formed ⌘C works trivially. Under mode-controlled conditions the
  external rewrite dies identically. Process identity is innocent.
- "Posting a replacement event fails too, so the delivery mechanism doesn't matter" —
  the replacement also had its payload set with `keyboardSetUnicodeString(length 1)`.
  That is why it died.

It also re-explains the ORIGINAL half-applied bug: rewriting only the keycode leaves
the window server's precomputed payload naming the OLD key — on a HARDWARE event that
payload is attached and stale (⌘C pasted); on a SysEvents event there is none attached,
so the system derives it fresh from the new keycode and the chord works. Both halves of
the old fix were individually right about a real problem and jointly fatal.

**The shipped fix** (`TerminalTap.remapChord`): rewrite `.keyboardEventKeycode` in
place AND `keyboardSetUnicodeString(stringLength: 0, unicodeString: nil)` — CLEAR, not
set. The system then re-derives the payload from the new keycode on delivery, matching
works, and the event keeps its hardware source identity (no fresh-event substitution
needed). keyUps are remapped by PAIR — a dictionary of which physical keycodes'
keyDowns were rewritten — never by current flags, because ⌘ is routinely released
before the letter and a flag-gated keyUp misses exactly those (the same trap that
invalidated a measurement harness earlier the same day).

Verified against the probe app with VTX's own build in `remapping` state: previously
dead ⌘C (kc9→kc8) fires Charlie, ⌘C-position (kc8→kc15) fires Romeo, untouched ⌘A
fires Alpha.

Harness traps this added on top of the report's list: bare `CGEvent` keyboard events
built in a CLI and posted to any tap location deliver fine but NEVER fire menu
equivalents (use System Events `keystroke` as the vehicle instead); and on macOS 26 a
background process may be DENIED activation, so a probe window must be forced frontmost
via System Events and VERIFIED frontmost immediately before every shot — two "fix
doesn't work" false negatives came from the probe quietly not having focus.

## Hai input mode trong MỘT bundle — 2026-08-18

Bố cục bàn phím Telex gõ lên (`keyboardLayoutID`) vốn là MỘT setting toàn cục: muốn
đổi QWERTY ↔ Colemak phải mở Settings. Cách để ⌃Space chuyển được như hai bàn phím
bất kỳ là khai báo **hai input mode** trong `ComponentInputModeDict` của `Info.plist`:

```
com.vtx.inputmethod.telex.vi          → "VTX Telex"   → keyboardLayoutID
com.vtx.inputmethod.telex.vi-colemak  → "VTX Colemak" → altKeyboardLayoutID
```

Mỗi mode là một `TISInputSourceID` riêng nên macOS liệt kê riêng, nhưng **chung một
process, một controller, một engine** — chỉ khác bố cục được ghim.

Những chỗ dễ sai:

- **Không có API hỏi ngược "mode nào đang chạy".** Kênh duy nhất là
  `setValue(_:forTag:client:)` với `kTextServiceInputModePropertyTag`. `InputModeState`
  cache lại từ callback đó; mặc định `.telex` để nếu IMKit không gửi thì rơi về đúng
  hành vi trước khi có tính năng này.
- **Đổi mode = đổi bàn phím giữa chừng.** Phải `dropComposition` trong callback: âm
  đang dựng dở được gõ trên bố cục KIA, commit nó vào mode mới sẽ ra chữ user không hề bấm.
- **Mỗi mode một file icon riêng, tĩnh** — `MenuIcon.pdf` (VX) và `MenuIconAlt.pdf` (★).
  `MenuIconSwitcher` (17/08) cho user đổi icon bằng cách GHI ĐÈ `MenuIcon.pdf` trong
  bundle đã ký; sau khi có mode thứ hai, ai từng chọn "ngôi sao" là hai mode chung
  badge — đã đo trên máy 18/08: `MenuIcon.pdf`, `MenuIcon2.pdf`, `MenuIconAlt.pdf`
  cùng một md5. Đã **gỡ hẳn** switcher: icon là metadata tĩnh của từng mode, đường
  ghi-đè-bundle không còn tồn tại, và `codesign --verify --deep --strict` lại dùng
  được làm bằng chứng bundle nguyên vẹn. Khôi phục `MenuIcon.pdf` về đúng nội dung
  lúc ký là seal lành lại ngay, không cần cài lại.
- **`reselectVietTelex()` phải chọn ĐÚNG mode đang dùng.** Nó vốn lấy source ĐẦU TIÊN
  khớp `inputSourceIsOurs` — với hai mode thì ai đang gõ Colemak cũng bị trả về Telex
  sau mỗi lần secure input nhả ra hoặc sau mỗi lần bấm hotkey toggle.
- `inputSourceIsOurs` khớp theo PREFIX bundle id nên mode mới tự động được nhận —
  sticky, tap reconcile, secure-input monitor không cần sửa.

- **Chọn mode của CHÍNH MÌNH bằng `TISSelectInputSource` thì `setValue` không đáng
  tin** (đo 30/09/2026, hotkey ⌃3/⌃4, debug log bật): Colemak → Telex báo `ok`, TIS đọc
  lại đúng `…telex.vi`, nhưng IMKit không gửi `Set value for tag` nào — không cả
  Deactivate/Activate vì vẫn là cùng một IME. `InputModeState` kẹt ở Colemak; lần
  chuyển kế về Colemak có callback nhưng thành no-op, nên menu và bố cục lệch nhau từ
  đó. ⌃Space không dính vì đi qua TextInputSwitcher. Code nào tự chọn mode qua TIS
  phải tự gọi `InputModeState.select` (xem `SwitchHotkey.selectDirect`).

Đổi metadata input mode ⇒ **notarize + logout/login một lần**. Đây đúng loại thay đổi
làm `AppleEnabledInputSources` bị dựng lại (xem mục ⌘R ở dưới) — export
`com.apple.HIToolbox` ra file trước khi cài.

## Tự cài một bố cục bàn phím (Colemak DH-Việt) — 2026-08-20

VTX không định nghĩa bố cục nào cả; nó **ghim** vào một layout đã cài trong máy. Nên
"đổi VTX sang bố cục X" thật ra là hai việc rời nhau: cài X thành một keyboard layout
của macOS, rồi trỏ VTX vào nó.

Bước trỏ ấy có **hai** khoá, không phải một (mục trên), và ghi nhầm khoá thì không có
triệu chứng gì — chỉ là bố cục vừa cài không bao giờ được dùng. Đo 20/08/2026: ghi
`keyboardLayoutID` trong khi bố cục mới thuộc về mode `.altLayout`, kết quả là mode
Colemak vẫn gõ bố cục cũ *và* mode Telex bị đổi oan, không mode nào kêu một tiếng. Đọc
`InputMode.pinnedLayoutID` để biết mode nào đọc khoá nào trước khi `defaults write`.

Bố cục DH-Việt — Colemak-DH-angle chỉnh lại cho luồng phím Telex — sinh ra bằng
`Scripts/make-dh-viet-layout.py`, hoán vị 11 keycode trên bản Colemak DH ANSI của
colemakmods. Số đo, corpus kiểm định và lý do từng cú đổi nằm ở repo `keybear`
(`docs/dh_viet_layout.md`). Ba điều đo được ở đây:

**Bundle cấp user KHÔNG cần logout.** Tài liệu và mọi hướng dẫn trên mạng đều bảo phải
đăng xuất, vì `## Registration only PERSISTS via the login scan` đúng cho *input
method*. Keyboard layout thì khác: chép vào `~/Library/Keyboard Layouts/` xong,
`TISCreateInputSourceList` thấy ngay trong cùng một phiên (đo 2026-08-20). Đừng bắt
người dùng đăng xuất cho một việc không cần.

**`TISInputSourceID` trong `Info.plist` bị bỏ qua.** Nó *trông như* chỗ khai id, nhưng
macOS tự dựng id từ `<keyboard name=>` của tệp `.keylayout`, bỏ khoảng trắng:

```
Info.plist  TISInputSourceID = …colemakdhviet.keylayout.ColemakDHViet
thực tế TIS trả về            …colemakdhviet.keylayout.ColemakDH-Viet
```

Ghim vào cái id trong plist thì `apply` báo `not installed` rồi im lặng không remap —
lại một kiểu hỏng không triệu chứng. Luôn đọc id thật ra bằng `TISCreateInputSourceList`
trước khi ghim.

**Hoán vị phải chạy trên CẢ TÁM key map, và mang theo attribute chứ không mang ký tự.**
Tệp nguồn có 8 map (thường, shift, caps, option, và các tổ hợp) cộng một bảng `action`
cho dấu Option. Một phím có thể là `output="q"` hoặc `action="14"` (phím chết); chép
`output` mà bỏ `action` thì bảng dấu Option lệch khỏi chữ, và sáu tháng sau mới lộ.
Script vì thế bê nguyên chuỗi attribute, và tự kiểm: sau hoán vị, tập keycode và
multiset giá trị của từng map phải y hệt bản gốc.

Kiểm chứng cuối cùng là `UCKeyTranslate` trên `kTISPropertyUnicodeKeyLayoutData` đọc
ra từ TIS — đúng đường VTX đi — chứ không phải đọc lại tệp XML mình vừa ghi.

Lưu ý ngược lại: `defaultAltLayoutID()` dò theo TÊN (`"colemak dh"` + `"ansi"`), nên khi
`altKeyboardLayoutID` trống nó vẫn rơi về **DH ANSI**, không phải DH-Việt. Bố cục này
chỉ được dùng khi có giá trị ghi thật.

**Sửa một bố cục đã bật thì ghi đè bundle là xong, không cần gỡ ra bật lại — 2026-09-23.**
Đổi `x` (ngã) từ góc phải trên vào ô Y và trả `;` về phím P: chạy lại script (nó
`rmtree` rồi ghi bundle mới cùng tên, cùng id), rồi `UCKeyTranslate` trên dữ liệu đọc từ
TIS trong CÙNG phiên, không bật/tắt gì, trả về `x` cho keycode 16 và `;` cho 35 — tức
bản mới đã được nạp; cơ chế cache bên trong thì chưa đo. **Nhưng VTX thì vẫn gõ `;`**:
`KeyboardLayoutOverride.apply` dựng bảng dịch một lần cho mỗi cặp (pinned, live) và
giữ trong `resolvedFor`, nên tiến trình VTX đang chạy không bao giờ đọc lại `uchr` mới.
Phải `pkill -x VTX` (macOS tự khởi động lại khi gõ) — user báo "vẫn thế" đúng như vậy.
Lý do đổi và số đo: keybear
`plans/reports/research-260923-1406-layout-comparison-vi-telex.md`.

Nạp lại KHÔNG tức thì — 2026-09-24: đưa `x` về phím P, `;` về ô Y, `z` về phím B. Chạy
`UCKeyTranslate` ngay sau khi script ghi xong vẫn ra bản CŨ (`x` ở kc 11) trong khi tệp
`.keylayout` trên đĩa đã đúng; chờ ~3 giây rồi chạy lại thì ra bản mới. Đọc sai bản cũ
ngay sau khi ghi thì chờ rồi đo lại, đừng kết luận là script hỏng.

## Menu badge metrics — match the system, measured — 2026-08-13

The badge looked small next to the system's own and no amount of margin tuning fixed
it. Measured off a screenshot of the open input menu, in device pixels:

```
A  (ABC)      badge 42x32   ink 16x17
CO (Colemak)  badge 40x32   ink 31x16
VX (square canvas)          badge 30x32   ink 22x12
```

macOS sizes the badge by ROW HEIGHT and keeps the canvas aspect, so a **square** canvas
can only reach 32 wide where the system's own are 40-42 — a 25% deficit, with
proportionally shorter letters. A square badge also cannot hold two letters at the
system's cap height without running them edge to edge, which reads as cramped. The
width has to come from the canvas: `MenuIcon.pdf` is **20x16**, ink at 78% of width and
50% of height (the measured "CO" proportions).

An older note here claimed macOS squishes a wide media box back to square. It does not
on macOS 26 — 20x16 renders undistorted.

Measure, do not eyeball: screenshot the open menu, then find each badge's dark bounding
box at a row near its top edge (solid there, so the label text further right is a
separate run and the knocked-out letters do not break it).

## Typing mechanism: NO marked text (Vietnamese habit)

Vietnamese typists expect: **no underline, caret always at the end**, characters
transform in place. So the controller does NOT use marked
text. Each engine transform is a minimal `(backspaces, insert)` diff applied in
place via `client.insertText(insert, replacementRange:)`, where the range is
`(selectedRange().location - backspaces, backspaces)`.

- This requires `client.selectedRange()` to return a real caret. It does in Cocoa
  apps (TextEdit, Safari, Mail, Office…). Verified: 0 "unusable" log events typing
  in TextEdit.
- Apps that return `NSNotFound` for `selectedRange()` (some terminals / Electron)
  can't be edited this way — the controller logs
  `selectedRange unusable … app=<bundleid>` (subsystem
  `com.viettelex.inputmethod.telex`, category `controller`) and best-effort inserts
  without deleting. Those apps need a per-app strategy (see checklist.md). Do NOT
  fall back to CGEvent backspaces from an IMKInputController: the synthesized
  Delete key re-enters `handle()` as `kDelete` and corrupts the engine — that was
  the original garbled-output bug.
**Dual-mode (final design).** Default = in-place (no underline). An unclassified
app is probed once (read-back after the first real replace); if it silently ignores
replacementRange (Terminal / iTerm — valid caret but no actual replace), it flips to
**marked-text mode** for every future keystroke and the choice is persisted
(`AppState.usesMarkedText` / `fallbackApps`). So normal apps stay clean (no
underline), and only terminals show the brief composing underline. This keeps the
IMKit architecture — no Accessibility permission, Mac-App-Store-compatible.

Why can't the no-underline feel cover iTerm too via pure IMKit? A CGEventTap app
that simulates real Backspace+retype keystrokes can, but that needs Accessibility
permission and cannot ship on the Mac App Store (sandbox forbids global event
posting). We chose the IMKit + App-Store path deliberately; terminals get marked
text as the trade-off — UNLESS the Developer ID build has Accessibility (see
terminal tap-mode below).

**Terminal tap-mode (Developer ID only).** Marked text in a terminal breaks shell
autocomplete (each key sits in the composition buffer until the boundary, so
zsh-autosuggestions / Tab never see partial input), and terminals also don't honor
IMKit `return true` suppression without a marked-text op — an IME literally cannot
stop the raw key there. So for terminal-class apps we bypass IMKit entirely:
`TerminalTapController` runs a `CGEventTap` (`.cgSessionEventTap`,
`.headInsertEventTap`) that intercepts keyDown BEFORE the terminal. Plain letters
pass through natively (shell sees them live → autocomplete works); a tone edit is
SUPPRESSED (return nil) and applied by synthesizing real Backspace + Unicode
(`SyntheticKeyboard`, posting to the session tap). Both Vietnamese AND autocomplete
work — the case pure IMKit cannot serve.

Key details (all learned the hard way):
- Needs Accessibility to create the tap and post events → Developer ID (non-sandbox)
  only. `usesTapMode` = `fallbackApps.contains(id) && AXIsProcessTrusted()`; the
  sandboxed MAS build can't be trusted and transparently stays on marked text.
- Re-entrancy: our posted events re-enter the tap and the IME. They are stamped via
  the event SOURCE's `userData` (`CGEventSource.userData = magic`) — the PER-EVENT
  `.eventSourceUserData` field does NOT survive posting; the source's value does.
  Both the tap and `handle()` check `isSynthetic` and pass them straight through.
  (Missing this caused a 9× Backspace cascade that wiped the line.)
- The tap only acts while VietTelex is the active input source (`imeActive`, set in
  activate/deactivateServer) so switching to ABC/US in a terminal really types
  English. It reads the frontmost app via `NSWorkspace`, and only for terminal
  (`fallbackApps`) apps; everything else passes through to the normal IMKit path.
- Grant/menu: the input-method menu's status line ("Tình trạng: Thiếu quyền")
  prompts + opens the Accessibility pane when clicked. After granting, restart the
  IME (or it re-attempts `TerminalTapController.start()` on the next activateServer).
- Gotcha: if Accessibility is stale (granted to an earlier signature) `AXIsProcessTrusted()`
  can return true while `CGEventPost` is silently dropped. Remove + re-add VietTelex
  in the Accessibility list to fix.
- **Gotcha: nothing expensive in the tap callback, or `tapDisabledByTimeout` leaks keys.**
  The callback runs per keystroke; if it's too slow the system DISABLES the tap
  (`.tapDisabledByTimeout`) and, until we re-enable it, physical keys fall through to
  the (terminal-broken) IMKit marked-text path → intermittent garbage
  ("wirwiwriaărirw" in a Claude Code TUI). Caused by calling
  `SpotlightDetector.isVisible` (a full `CGWindowListCopyWindowInfo` enumeration) on
  every key — now cached with a ~200ms TTL. Keep the callback O(1): set/dict lookups
  only, no window-list/AX/Workspace scans per key.
- **Gotcha: the IMKit controller and the tap MUST decide "is this a tap app?" from the
  SAME source.** The tap uses `NSWorkspace.frontmostApplication`; the controller used
  `currentBundleID` (the IMK client id from activateServer), which can be nil/stale.
  When nil, the controller thought "unknown app → in-place" and composed into a
  terminal the tap was already handling; a leaked physical key (brief tapDisabled
  window) then got composed by IMKit → intermittent garbage in iTerm/Claude Code
  ("Khoông..."). Debug snapshot showed `App: ?` + `in-place` while the tap was running.
  Fix: the controller's tap-defer check also consults `NSWorkspace.frontmostApplication`,
  so the two never disagree.
- **Arrow / navigation / F-keys must pass through, never re-emit as text.** In iTerm,
  `keyboardGetUnicodeString` returns arrows as CONTROL chars (len 1): Left 0x1C, Right
  0x1D, Up 0x1E, Down 0x1F — NOT the 0xF700–0xF8FF function-key range (that range shows
  up in some other apps). The non-letter branch would `emitBoundary` + `reemit` them as
  INSERTED TEXT (keyboardSetUnicodeString), so the terminal got a raw 0x1C instead of the
  arrow's escape sequence (`ESC[D`) → cursor/history navigation dead. Fix: in `handle()`,
  if `buf[0] < 0x20` (any control char — Return/Tab/Esc/Backspace are already handled by
  keycode before this point) or in 0xF700–0xF8FF, flush the word and `return pass` to
  deliver the real key. Verified with file-logging (`/tmp/viettelex-tap.log`) because
  os_log is not captured for this background input-method agent.
- **Fast-typing race → force strictly-increasing timestamps on every posted event.**
  Symptom: slow typing is correct, fast typing corrupts order — `nuwax` (→ "nữa")
  came out "nuẵ" (= as if "nuawx": the 'a' overtook the ư edit from 'w'). Root cause:
  `CGEvent.post` delivers in TIMESTAMP order, and events we create back-to-back get
  equal/near-equal `mach_absolute_time` stamps, so the window server reorders same-
  stamp events. Fix: `SyntheticKeyboard.stamp()` sets each posted event's `.timestamp`
  to `max(mach_absolute_time(), lastStamp+1)` before posting — strict monotonic order,
  FIFO restored. (Verified decisive: adding os_log to the hot path also "fixed" it by
  adding latency between posts — a Heisenbug; the timestamp fix holds with NO logging,
  ~17/17 fast `nuwax` correct.)
- **Native fast path + in-flight guard (fewer synthetic round trips).** Originally
  EVERY key was suppressed and re-emitted synthetically so that ordering versus
  synthetic edits could never break. That costs 2 posted events per plain letter.
  The current design restores native passthrough for NON-TRANSFORMING letters,
  guarded by an in-flight counter: each posted synthetic keyDown increments it, and
  it decrements when that event re-enters the tap. A letter passes natively ONLY
  when the counter is 0 (queue drained); while a burst is draining, keys still go
  through the timestamped synthetic channel. The tap callback is serial, so the
  decision cannot race; a 500ms silence self-heals a counter wedged by a dropped
  event (tap flap). Backspace/Return/Tab on an empty buffer get the same guard.
  Kill switch if reordering ever reappears on some setup:
  `defaults write com.viettelex.settings tapNativeFastPath -bool false`.

Two in-place gotchas (both fixed):
- **`insertText("", replacementRange:)` is a no-op in some apps (TextEdit).** So a
  pure-deletion backspace (delete a glyph, insert nothing) silently did nothing;
  the engine drained invisibly and only the Nth physical Backspace deleted. Fix:
  for a backspace whose action has an empty insert, return `false` and let the
  physical Backspace delete the (single) char. A tone-replacing backspace
  ("toán"→"tóa") has a non-empty insert and still goes through insertText.
- **Do NOT call `selectedRange()` after every insert.** Under fast typing it returns
  a stale caret (the app hasn't applied the previous insert yet), so the next
  replace lands at the wrong offset and corrupts the word ("được"→"đựoc"). Fix:
  track the composition locally — `anchor` (caret at the word's first key, read
  once) + `onLen` (UTF-16 length on screen) — and compute every replace range from
  those, not from a fresh selectedRange().
- **Never mix system passthrough-inserts with your own insertText.** Returning
  `false` for a non-transforming letter lets the SYSTEM insert it, on a different
  (async) channel than the `insertText` used for transforms. Under fast typing the
  system insert lags behind the insertText, they land out of order, and the word
  corrupts (still "được"→"đựoc" even with local tracking). Fix: insert EVERY
  composing letter yourself with `insertText` (consume the key, return true) so all
  edits go through one ordered channel. Likewise do backspace via insertText
  (rewrite the whole composition), reserving the physical Backspace only for
  deleting the final remaining glyph (where insertText("") would no-op).

Check the log after typing in a new app:
```bash
log show --last 5m --predicate 'subsystem == "com.viettelex.inputmethod.telex"' --style compact | grep unusable
```

## Registration only PERSISTS via the login scan

`TISRegisterInputSource` returns noErr and makes the source appear **transiently**
in `TISCreateInputSourceList`, but `cfprefsd` wipes it on reload — it does NOT
persist. The durable registration happens during the **login scan** (log out / log
in). So: install the correct, notarized, fresh-id bundle, then log out / log in
once. After that it stays.

Do NOT `killall cfprefsd` after registering — it erases the transient registration.

## ⌘R trong Xcode huỷ đăng ký input source — 2026-08-15

Triệu chứng: VTX **biến mất khỏi menu bar**, không crash, không có gì trong DebugLog.
App vẫn hoàn toàn lành — `spctl` → `accepted / Notarized Developer ID`, `stapler
validate` → worked, process chạy đúng từ `~/Library/Input Methods/`. Nhưng:

```
AppleEnabledInputSources = [ com.apple.inputmethod.VietnameseSimpleTelex, ABC,
                             CharacterPalette, PressAndHold ]
AppleInputSourceHistory  = [ ABC, Colemak DH ANSI, com.vtx.inputmethod.telex.vi ]
```

VTX rớt từ **enabled** xuống chỉ còn trong **history**. Đây không phải VTX bị nhắm
riêng: **layout Colemak DH ANSI của user cũng mất** khỏi enabled, và macOS tự nhét
`VietnameseSimpleTelex` của Apple vào thế chỗ — dấu hiệu điển hình của việc cả
enabled list bị dựng lại từ mặc định.

> **Đọc lại 13/09.** Triệu chứng ở mục này là thật: VTX biến khỏi menu bar, và `pgrep` ra
> hai process. Còn bảng plist ở trên thì tự nó không chứng minh được gì — key
> `AppleEnabledInputSources` bị cũ trên macOS 26 và có thể thiếu VTX trong khi VTX vẫn
> bật (mục 12–13/09 bên dưới). Muốn biết VTX có bật không, hỏi TIS:
> `swift Scripts/check-input-source.swift`.

Thủ phạm — `pgrep -lf VTX` ra **hai** dòng:

```
760    /Users/xkhanhs/Library/Input Methods/VTX.app/Contents/MacOS/VTX
33265  ~/Library/Developer/Xcode/DerivedData/VietTelex-cjvb…/Build/Products/Debug/VTX.app/…/VTX
```

`mdfind -name VTX.app` ra **ba** bundle: bản thật + `Build/Products/Debug` +
`Build/Products/Release` trong DerivedData mặc định của Xcode.

Mấu chốt: hai script cài đặt đều build vào `${TMPDIR}/vtx-derived-dev`, **không** dùng
`~/Library/Developer/Xcode/DerivedData`. Nên thư mục đó chỉ có thể sinh ra từ ⌘B/⌘R
trong **Xcode.app GUI** — và ⌘R còn *chạy* bản build đó. Bản chạy mang đúng
`com.vtx.inputmethod.telex_Connection` như bản đã cài, hai process giành một
connection name, và macOS xử lý bằng cách dựng lại toàn bộ enabled list.

Điều này khớp với ghi chú "Registration only PERSISTS via the login scan" ở trên:
đăng ký vốn mong manh, một bundle trùng connection name đủ để thổi bay nó.

Luật: **build VTX bằng `Scripts/*-install.sh`, không bao giờ ⌘R trong Xcode.** Mở Xcode
để đọc/sửa code thì vô hại — chỉ tránh Run. `$TMPDIR/vtx-derived-dev` an toàn hơn vì
nằm ngoài Spotlight (`mdfind` không thấy) nên không bị macOS tự khởi chạy.

Kiểm tra sức khoẻ (đúng 1 dòng, đúng đường dẫn `~/Library/Input Methods/`):

```bash
pgrep -lf VTX
# KHÔNG dùng mdfind — Spotlight không index $TMPDIR (xem mục 12–13/09). Hỏi LaunchServices:
lsregister -dump | grep -E '^path:.*/VTX\.app \(0x'   # đúng 1 dòng, bản trong Input Methods
```

Khôi phục sau khi đã dọn: ghi lại `AppleEnabledInputSources` bằng `defaults export` →
sửa → `defaults import com.apple.HIToolbox`, rồi **logout/login** (đọc lại ngay sau
import thì thấy đúng, nhưng menu bar chỉ cập nhật sau login scan). Đừng `killall
cfprefsd`. Cũng nhớ thêm lại layout non-Apple đã mất cùng — nó rơi im lặng.

Trước khi đụng tới đường khôi phục này, xác nhận VTX **thật sự** không bật: nhìn menu bar,
hoặc hỏi TIS bằng `swift Scripts/check-input-source.swift`. Đừng tin riêng key plist.

Bẫy phụ khi dọn: `~/Library/Preferences/com.viettelex.settings.plist` **KHÔNG** phải rác
của upstream — đó là suite settings VTX đang dùng thật (xem `CLAUDE.md`). Xoá nó là mất
`manualAppModes`, `keyboardLayoutID`, toàn bộ cấu hình người dùng.

### `AppleEnabledInputSources` không đo được gì — hai "sự cố" 12–13/09 không có thật

Tối 12/09 và sáng 13/09 mục này từng ghi "VTX rớt khỏi `AppleEnabledInputSources`" hai lần,
kèm cơ chế và cách khôi phục. **Cả hai lần đều không xảy ra.** Thứ duy nhất "rớt" là một
key plist đã cũ. Ghi lại để lần sau đừng đo bằng thước này nữa.

Cái đã được đọc lúc đó:

```
defaults read com.apple.HIToolbox AppleEnabledInputSources
  = [ ABC, Colemak DH ANSI, CharacterPalette, PressAndHold ]      # không có VTX
AppleInputSourceHistory = [ …, com.vtx.inputmethod.telex.vi-colemak, com.vtx.inputmethod.telex.vi, … ]
```

Cái thật sự đúng, ở cùng những thời điểm đó:

- **Người dùng:** VTX chưa bao giờ biến khỏi menu bar, cũng không phải thêm lại lần nào.
- **Log hệ thống, 2026-09-12 22:57:15**, ngay trong khoảng bị ghi là "rớt": HUD của ⌃Space
  in `tsmEnabledInputSourceIDs = ("com.vtx.inputmethod.telex.vi-colemak",
  "com.vtx.inputmethod.telex.vi", "com.apple.keylayout.ABC")`. Danh sách thật của TSM
  **có** VTX, và **không có** `Colemak DH ANSI`, thứ plist lại liệt kê. Plist lệch khỏi
  trạng thái thật theo cả hai chiều.
- **TIS, 2026-09-13**, lúc plist vẫn thiếu VTX:
  ```
  com.vtx.inputmethod.telex.vi          enabled=Y  selected=N  selectCapable=Y
  com.vtx.inputmethod.telex.vi-colemak  enabled=Y  selected=Y  selectCapable=Y
  ```
- Không có bản ByHost nào của `com.apple.HIToolbox`, và trong cả hai khoảng thời gian log
  **không có sự kiện gỡ input source** nào.

Luật: **hỏi TIS**, qua `swift Scripts/check-input-source.swift`. Một sự cố chỉ được tính
khi menu bar thật sự cho thấy nó.

#### Phần đo thật: LaunchServices giữ bản đăng ký thừa

Đi tìm nguyên nhân cho cái "sự cố" không có thật ấy lại lòi ra mấy điều đúng, đo trực tiếp,
không phụ thuộc plist.

Sau vài lượt `xcodebuild … test` (có truyền `-derivedDataPath "$TMPDIR/vtx-derived-test"`)
và một lần `notarize-install.sh`, `lsregister -dump` ra **bốn** bản đăng ký cho
`com.vtx.inputmethod.telex`, trong khi `mdfind -name "VTX.app"` chỉ ra **một**:

```
path: ~/Library/Developer/Xcode/DerivedData/VietTelex-ffscvufezyyl…/Debug/VTX.app   reg 2026-09-12 23:04
path: $TMPDIR/vtx-derived-test/Build/Products/Debug/VTX.app                        reg 2026-09-13 08:47
path: $TMPDIR/vtx-derived/Build/Products/Release/VTX.app                           reg 2026-09-13 08:49
path: ~/Library/Input Methods/VTX.app                                              reg 2026-09-13 08:49
```

Log lúc 08:46:13 cho thấy LaunchServices ánh xạ bundle id sang chính bản test host:
`"com.vtx.inputmethod.telex" = "/private/var/folders/…/T/vtx-derived-test/…/VTX.app"`.

- **Vị trí build không ngăn được việc đăng ký.** Test hosted (`TEST_HOST` = `VTX.app`)
  khởi chạy và đăng ký bundle ở bất cứ đâu nó được build. `xcodebuild` trần không có
  `-derivedDataPath` thì ghi vào DerivedData mặc định.
- **Xoá thư mục không huỷ đăng ký.** Bản ghi đầu tiên trỏ vào thư mục đã `rm -rf` từ tối
  hôm trước mà vẫn còn sống.
- **`mdfind` không thấy gì ở đây**, vì Spotlight không index `$TMPDIR`.
- **Script cài đặt cũng để lại một bản:** thư mục build Release của `notarize-install.sh`.
- **`lsregister -u <path>` gỡ được cả ba**, kể cả bản mà thư mục đã mất (exit 0). Dump lại
  còn đúng một.

Mức chắc chắn: bốn bản đăng ký thừa là thật. Còn chuyện chúng **gây ra** triệu chứng gì
cho người dùng thì **chưa có bằng chứng nào**: sáng 13/09 LaunchServices giữ bốn bản mà VTX
vẫn chạy bình thường. Sự cố 15/08 thì khác: triệu chứng là thật, và nó đi kèm *hai
process* VTX chạy song song, không chỉ là bản đăng ký.

Vẫn giữ một bản cho sạch. Cả hai script cài đặt giờ `lsregister -u` bản build của mình
ngay sau khi cài, và cảnh báo nếu số bản khác 1. Kiểm tra bằng tay:

```bash
lsregister -dump | grep -E '^path:.*/VTX\.app \(0x'   # đúng 1 dòng, bản trong Input Methods
pgrep -lf VTX                                         # đúng 1 process
```

## Hai VietTelex trên Chrome Remote Desktop — local phải tắt (2026-09-16)

Triệu chứng: remote bằng **Chrome Remote Desktop** (`remotedesktop.google.com`),
cả máy đang ngồi gõ lẫn máy bị điều khiển đều cài VietTelex → gõ có dấu con trỏ
nhảy loạn.

Không phải editor web hỏng `replacementRange`. Chrome (axDetect) coi canvas CRD
là page content → **tap Backspace+retype**. CRD bắt những phím đó (kể cả ⌫
synthetic) gửi scancode sang guest; VietTelex bên guest cũng compose. Hai bộ gõ
cùng sửa một dòng.

Native RDP (Windows App, Screen Sharing, AnyDesk…) đã passthrough theo bundle id.
CRD tab thường không có bundle riêng — vẫn `com.google.Chrome` — nên phải dò
**URL web area** (`ClientPolicy.isRemoteDesktopURL`) rồi passthrough cả tap lẫn
IMKit, để chỉ IME máy remote gõ. Ô omnibox của Chrome không đụng (vẫn
selection-replace).

PWA / "Install app" thì **có** bundle riêng
(`com.google.Chrome.app.cmkncekebbebpfilplodngbpllndjkfo`, field 18/09/2026).
Thiếu id đó trong `chromeRemoteDesktopExtensionIDs` thì cửa sổ PWA là app lạ →
TAP (không scan URL) → `thuw` thành `tha`: unicode insert của tap post
`virtualKey: 0` (`kVK_ANSI_A`), CRD chỉ chuyển scancode.

Đừng "sửa" bằng cách pin cả Chrome sang passthrough: phá gõ tiếng Việt mọi tab.

## WebKit KHÔNG nuốt synthetic — nó bỏ event ĐẾN CÙNG LÚC (đo 2026-08-19)

Sửa lại hiểu biết từ #44/#47: comment cũ ghi "Safari/WebKit macOS 26 nuốt synthetic
burst của tap" — **sai cơ chế**. Đo trực tiếp vào page content Safari (probe tự
post + user đọc màn hình, macOS 26):

| Thí nghiệm | Kết quả |
|---|---|
| 1 ký tự qua `.cghidEventTap` | **sống** |
| 1 ký tự qua `.cgSessionEventTap` | **sống** |
| 3 ký tự, nghỉ 40ms giữa các phím | **sống** |
| burst `⌫ ⌫ + XY`, **không nghỉ** (gap 0µs) | **BỊ NUỐT TRỌN** |
| cùng burst, gap **1ms** giữa mỗi event | **sống** |
| gap 3ms / 5ms / 10ms / 20ms | **sống** |

Kết luận: điểm post KHÔNG quan trọng (HID và session như nhau); thứ bị bỏ là các
event mang timestamp/thời điểm **quá sát nhau** — WebKit coalesce hoặc rate-limit
chuỗi event không có gốc phần cứng. **Thêm ~1ms nhịp giữa mỗi event là burst sống
hoàn hảo** (⌫ ăn đúng, thứ tự đúng).

Hệ quả: lớp bug #44 (Safari), #47 (Spark), Outlook, MarkEdit đáng lẽ chữa được
bằng NHỊP, không phải bằng cách né sang in-place/marked. Xác nhận chéo: bộ gõ
event-tap khác (xkey) dùng injection delay 1000–6000µs mỗi phím — giờ biết vì sao
họ cần nó. Cái giá của nhịp: tone edit 1⌫+1 chữ = 4 event ⇒ ~4-8ms, dưới một
frame 60Hz, không cảm nhận được.

Ghi chú đo: process đo có `canPostEvents=true` nhưng `AXIsProcessTrusted()` báo
true trong khi đọc AX trả `-25204` (kAXErrorAPIDisabled) — post được mà đọc
không được. Đây lại là một biến thể "AXIsProcessTrusted nói dối", cùng họ với
mục stale-grant ở trên: dùng preflight đúng-quyền, đừng tin cờ tổng.


### …nhưng NHỊP KHÔNG DÙNG ĐƯỢC trong kiến trúc tap hiện tại (thử và REVERT 19/08)

Đã thử đúng lời giải mà bảng đo chỉ ra: gap 2ms giữa mỗi event (chỉ họ WebKit),
ngân sách 30ms/burst, bỏ carve-out để page content Safari đi tap. Kết quả
field-test NGAY ca đầu (comment TikTok, gõ nhanh): `chuur tichj gif` → **"chu
ticị gi"** — mất dấu, lộn chữ. Revert toàn bộ.

Nguyên nhân: `SyntheticKeyboard.apply` chạy **TRONG tap callback**, và callback là
SERIAL — mỗi µs nghỉ trong đó là một µs phím thật của user bị chặn ở cửa. Gõ
nhanh (~30ms/phím) mà burst giữ cửa 8-30ms thì phím kế tiếp dồn lại và engine
mất đồng bộ với màn hình. Nhịp cứu được WebKit nhưng phá chính hợp đồng
"engine ↔ màn hình" mà cả kiến trúc tap dựa vào.

Nghĩa là: **gap-0 không phải sơ suất, nó là hệ quả bắt buộc của việc post đồng bộ
trong callback.** Muốn dùng nhịp thì phải đổi kiến trúc: post burst trên một
serial queue RIÊNG (callback trả về ngay), và khi đó phải thiết kế lại toàn bộ
phần đồng bộ hiện có — `queueDrained`, in-flight counter, thứ tự với phím thật,
guard echo của Electron. Đó là việc lớn, chưa làm.

Cho tới lúc đó, đường né vẫn là đường đúng cho lớp WebKit: page content Safari →
IMKit in-place (carve-out #44), editor nào phá in-place → marked theo host
(`markedFieldURL`: Google Docs canvas, TikTok comment box). Bảng đo ở mục trên
vẫn giá trị — nó nói *vì sao* burst chết, và rằng ranh giới không phải "WebKit
chặn synthetic".


## Editor web lớp marked: KHÔNG chốt được từ cuối nếu không có event THẬT đi sau — 2026-08-19/20 (TikTok/Safari)

Field: comment box TikTok trên Safari, gõ "thử xem" + Enter → post ra **mỗi
"thử"**. Đường đi: Safari page content → in-place (carve-out #44), editor TikTok
phá in-place → `markedFieldURL` cho về marked; ở marked, Enter phải chốt
composition trước.

**SÁU ngả đã thử, đo từng ngả, VỠ CẢ SÁU:**

| Ngả | Kết quả |
|---|---|
| nuốt + re-post Enter ngay (hành vi mặc định) | mất từ cuối |
| nuốt + re-post hoãn 60ms | mất từ cuối |
| nuốt + re-post hoãn 300ms | mất từ cuối |
| KHÔNG nuốt, để Enter thật đi sau commit | mất từ cuối |
| chốt + post space SYNTHETIC rồi Enter | mất từ cuối |
| nuốt hẳn (chốt), user bấm Enter lần hai | **vẫn** mất từ cuối |

Ngả cuối là bằng chứng quyết định: nếu chỉ là chuyện thứ tự thì "chốt rồi để user
tự bấm" phải đúng. Nó vẫn sai ⇒ **`insertText` commit KHÔNG vào DOM chút nào** khi
không có event THẬT của người dùng đi sau. Đối chứng trong cùng câu: từ "thử" —
chốt bởi **space thật** — luôn vào; space **synthetic** thì không. Tức editor
phân biệt event thật/giả ở tầng nào đó trong đường composition; không API nào của
IME chạm tới được.

**Chốt: đây là GIỚI HẠN ĐÃ BIẾT, không sửa.** Ngả "Enter hai lần" đã revert vì
không cứu được TikTok mà lại làm Google Docs tệ hơn (Enter hai lần mới xuống dòng).

Workaround cho user (đã field-verify 20/08):
1. **Bấm dấu cách trước Enter** — space thật chốt được từ cuối. ✅ xác nhận đủ chữ.
2. **Dùng Chrome cho TikTok** — page content Chromium đi kênh tap, không dính lớp này.

Đừng thử lại sáu ngả trên mà chưa có bằng chứng mới (ví dụ macOS/WebKit đổi hành vi).


## WKWebView + in-place: `deactivateServer` sau ⌫ rồi khoá phím — MarkEdit, đo 2026-09-13

Field: MarkEdit (`app.cyan.markedit`, WKWebView + CodeMirror 6), VTX Colemak, gõ một
lúc rồi ⌫ sửa → mọi phím sau đó beep, không chữ nào vào; Alt-Tab ra vào là gõ lại
được. Tái hiện được **không cần người gõ**: `Scripts/ime-drive.swift` bơm CGEvent thật
(HID tap) rồi đối chiếu `log show` theo mốc từng phím; đọc màn hình bằng
`Scripts/ax-read-text.swift` (screencapture bị chặn quyền).

Chuỗi tối thiểu, lặp 12/12 lần: `mootj` · ⌫ ⌫ · `t` (hoặc ⌘A · ⌫ · chữ đầu).

```
17:39:43.786  VTX  Inserting text            ← chữ `t` sau ⌫⌫, insertText(range: caret,0)
17:39:43.805  VTX  Deactivate Server         ← 19 ms sau; MarkEdit vẫn key window
17:39:44.057  VTX  Activate Server           ← +250 ms, client vẫn app.cyan.markedit
17:39:43.9…   MarkEdit  ModelBundle instruct_3b / runJavaScriptInFrame / SFSafariPlatformSupport
              credentialSelected: nil       ← MỖI phím sau đó: WebKit tự xử lý, không tới IME
```

Sau `Activate Server` không phím nào tới `handle()` nữa (WindowServer vẫn giao
keyDown cho MarkEdit). Một ⌘-chord (⌘A) hoặc đổi app mới mở lại đường IME.

| Biến | Kết quả |
|---|---|
| VTX Colemak, live = DH-Việt (không remap) | **khoá** |
| VTX Colemak, live = DH ANSI (remap) | **khoá** |
| VTX Telex, live = ABC | **khoá** — bảng "Telex OK" trong handoff cũ là do nhịp tay |
| Layout thuần, không IME | không lỗi, chữ đúng |
| ⌫ rồi nghỉ ≥ 1,5 s mới gõ chữ | thường không lỗi, nhưng KHÔNG chắc (T2/T4 vẫn khoá) |
| MarkEdit ghim **marked** | **không** deactivate, đủ chữ, cả hai chuỗi |

Điểm phân biệt lành/dữ: WebKit đôi lúc tự bắn cặp `Deactivate`+`Activate` cách nhau
1 ms ngay tại ⌘A hoặc ⌫ — sau cặp đó gõ tiếp bình thường. Khi cặp đó KHÔNG xảy ra ở
⌫, lệnh `insertText` kế tiếp của IME là thứ kích nó, và lần này `Activate` về sau
250 ms với phiên IME đã chết. Tức WebKit hoãn một lần reset input context sau khi
xoá, và reset đó rơi đúng giữa insert của IME. Không phải: remap layout, ký tự
0x08, VTX tự đổi source, mất key focus, TerminalTap, icon caret, WordLog — đều đã
loại có số đo (xem `plans/reports/handoff-260913-1730-markedit-colemak-beep.md`).

Đã LOẠI những thứ từng nghi: `NSBeep` không hề xuất hiện trong unified log dù app
beep — đừng dùng nó làm dấu hiệu; `log stream` rớt message ở nhịp 50 ms/phím,
dùng `log show --start`.

**Đã thử né bằng dev-install (V1, cùng ngày): chữ thường chèn `kNoRange` thay vì
`(caret,0)`.** Kết quả: 4/4 chuỗi **hết `Deactivate Server`**, mọi phím tới VTX —
nhưng chữ SAI: `xin`⌫ → "xx", `mootj`⌫⌫`t` → "tj". Nguyên nhân lộ ra trong log:
ngay sau ⌘A·⌫ WebKit trả `selectedRange` caret=1 cho tài liệu RỖNG, và sau rewrite ⌫
IMK `attributedSubstring` nói 3 ký tự trong khi AX nói 1 (`axMatch2=no imkMatch2=yes`).
Tức UI-process của WebKit cache selection/text CŨ so với DOM; VTX neo anchor/onLen
trên số cũ → range rewrite lệch. Với range tường minh, insert rơi NGOÀI tài liệu
thật → WebKit deactivate + khoá; với `kNoRange` thì không deactivate nhưng rewrite
⌫ kế tiếp vẫn dùng anchor sai → mất chữ. Cả hai nhánh in-place đều thua vì đọc-lại
của WKWebView không tin được ngay sau xoá — đúng họ bug "modeless IME staging" của
WebKit main 2026. Đã revert V1.

Chốt: `app.cyan.markedit: marked` trong `typing-modes.yml` (tap đã hỏng từ 14/08,
in-place khoá phím hoặc mất chữ). Mở lại chỉ khi WebKit/CodeMirror đổi hành vi.
WebKit `main` (04–06/2026) có cả một chuỗi bug về IME "modeless commit" (chèn qua
`insertText:replacementRange:` không marked text, nêu đích danh VietnameseSimpleTelex)
trong editor WebKit — kể cả một bug "confirming composition results in beep"; đường
`setMarkedText:` không nằm trong chuỗi đó. Trích dẫn và số bug:
`plans/reports/researcher-260913-1745-webkit-imk-deactivate.md`.

## Debug commands

**`log` is a zsh builtin.** `log show …` silently runs the builtin and fails; with
`2>/dev/null` it just returns nothing, which reads as "the app logs nothing" and sent a
whole debugging session down the wrong path. Always `/usr/bin/log`.

```bash
# What is the app actually deciding? (needs debugLogging on)
/usr/bin/log show --last 10m --info --debug \
  --predicate 'subsystem == "com.vtx.inputmethod.telex"' --style compact

# Which layout is live under the input method right now?
swift -e 'import Carbon; let s=TISCopyCurrentKeyboardLayoutInputSource().takeRetainedValue(); print(Unmanaged<CFString>.fromOpaque(TISGetInputSourceProperty(s,kTISPropertyInputSourceID)!).takeUnretainedValue() as String)'
```

```bash
# Is it registered right now?
swift -e 'import Carbon; let l=TISCreateInputSourceList(nil,true)!.takeRetainedValue() as! [TISInputSource]; for s in l { if let p=TISGetInputSourceProperty(s,kTISPropertyInputSourceID){ let id=Unmanaged<CFString>.fromOpaque(p).takeUnretainedValue() as String; if id.contains("vtx"){print(id)} } }'

spctl -a -t exec ~/Library/Input\ Methods/VTX.app          # must be "accepted"
xcrun stapler validate ~/Library/Input\ Methods/VTX.app    # must be "worked"
otool -ov ~/Library/Input\ Methods/VTX.app/Contents/MacOS/VTX | grep TelexInputController  # must be _TtC9VietTelex...
```

## Dev loop (minimize logouts)

- **Engine only** (`TelexCore`): `swift test` — no install, no logout.
- **IMK / controller / Info.plist**: `Scripts/notarize-install.sh` (~2 min for
  notarization) then log out / log in ONCE. As long as the bundle id does not
  change and each install is notarized, the id stays healthy and one logout after
  the first correct install is enough; subsequent notarized swaps of the same id
  refresh in place after re-selecting the input source.

## InputMethodConnectionName MUST be "<bundle-id>_Connection" (sandboxed clients)

Shipped for months as `VietTelex_Connection` — worked everywhere we tested, then
field reports: WhatsApp (MAS, sandboxed) typed NOTHING with VietTelex selected.
The input-source menu even showed no VietTelex section in those apps, and
activateServer never fired: a sandboxed client's NSConnection lookup of the IME
connection fails unless the name follows the modern convention
`$(PRODUCT_BUNDLE_IDENTIFIER)_Connection`. Non-sandboxed apps (Terminal, Chrome,
Electron) connect fine with any name — which is exactly why this hid for so long:
sandboxed apps were "covered" by the tap (needs Accessibility) and the IMKit path
never got exercised there until the tap was off.

Changing the name requires a logout/login (it is input-source registration
metadata). Diagnosis trail: missing menu section per-app → zero activateServer in
DebugLog → sandbox entitlement check → naming convention (vChewing dev guidelines).

## A *new* keyboard-layout bundle needs a logout; a replaced one does not — 2026-09-23

`Scripts/make-dh-viet-layout.py` says a user-level bundle "is registered
immediately — no logout". That is true only for the case it was measured in:
overwriting a bundle whose id TIS already knows. Installing a bundle with a
**new** id does not register until logout.

Measured while publishing the layout as its own repo (`xkhanhs/colemak-viet`).
A fresh bundle — new `CFBundleIdentifier`, new `TISInputSourceID`, new layout id
— written to `~/Library/Keyboard Layouts/` did not appear in
`TISCreateInputSourceList(nil, true)` at all, while every previously installed
layout did. The control experiment is the part worth keeping: copying the
**known-good, currently-serving** `Colemak DH-Viet.bundle` to a new name and id
produced exactly the same silence. So an absent input source is evidence about
registration timing, not about the .keylayout being malformed — do not go
debugging the XML, as this session started to.

The file itself can still be checked without logging out: DTD-validate it
against `/System/Library/DTDs/KeyboardLayout.dtd` (probe copy with the XML 1.1
control references neutralised, since xmllint has no 1.1 parser), then diff its
key maps against the bundle macOS is serving right now.

## Renaming a layout in the input menu: localize, never touch the name — 2026-09-29

The input-source id of a layout is built from `<keyboard name=>` (see
`Scripts/make-dh-viet-layout.py`), and VTX Colemak (`altKeyboardLayoutID`) plus
PasteMe pin `…keylayout.ColemakDH-Viet`. To show "DH-Việt" instead of
"Colemak DH-Viet" the bundle got `en.lproj`/`vi.lproj/InfoPlist.strings` with
`"Colemak DH-Viet" = "DH-Việt";` — id unchanged. On an ALREADY-registered bundle
this took effect without a logout: after `touch` on the bundle and
`killall TextInputMenuAgent TextInputSwitcher`, `kTISPropertyLocalizedName` read
back `DH-Việt` within 3 s. The icon was swapped the same way (a template `.icns`
plus `TISIconIsTemplate = true` in `KLInfo_<name>`), with two traps seen in the
menu: (1) right after the swap it showed a SOLID square — the old, fully opaque
CO/DH icon still cached but already drawn as a template (alpha only); touching
the `.icns` and bouncing `TextInputMenuAgent` again loaded the new one. (2) Any
SQUARE icon — with margins or full-bleed — rendered shorter and narrower than
VX: the menu sizes icons by row height and keeps their aspect, and an .icns is
square by format. The 20x16 pt badge rasterized to a 1x+2x TIFF and saved under
the `<layout>.icns` name drew exactly as tall and wide as VX — **for one day**.
On 2026-09-30 the DH-Việt row in the menu had no icon at all: the layout's
`kTISPropertyIconRef` (no `kTISPropertyIconImageURL` exists for a keylayout)
rendered to 0 opaque pixels out of 1,048,576, and `touch` + bouncing both agents
did not change that. IconServices decodes `.icns` by format, not by content; the
TIFF had only been drawn while something still held an earlier decode. A real
`.icns` (iconutil, badge filling the square's width) read back 634,144 opaque
pixels at once. Accept the slightly smaller square badge: it is the one form that
survives a cache rebuild. Don't use a disguised non-icns file again.

## A disabled layout comes back at login if it is the "current keyboard layout" — 2026-09-29

Colemak DH ANSI reappeared in the input menu after every restart although the
user kept removing it. `com.apple.HIToolbox` held
`AppleCurrentKeyboardLayoutInputSourceID = …ColemakDHANSI`: the layout an input
method is entered WITH is remembered and re-enabled. VTX was not the cause (no
`TISEnableInputSource` outside the pkg installer). Fix: select the wanted layout
(DH-Việt) once so it becomes the remembered one, then remove the other bundle
(`brew uninstall --cask colemak-dh`). Also measured: `TISEnableInputSource` on a
third-party layout returned `noErr` and left it disabled (read back
`IsEnabled = 0`), so enabling a layout has to be done by the user in System
Settings. `TISDisableInputSource` on the unwanted one did work.

## The pinned-layout remap broke other tools' synthetic paste — 2026-11-15

With the Colemak mode pinned over macOS's ABC, a ⌘ + keycode 9 posted by another
process (Mactimate, and the same shape Raycast, Alfred and Keyboard Maestro use for
paste) did not paste in TextEdit: the tap's chord remap re-addressed it as if the
user had pressed the key at keycode 9 on the pinned layout, which is C. The same
event posted at `.cgAnnotatedSessionEventTap`, past VTX's session tap, pasted. The
tap path's letter remap did the same to typed text: a tool posting keycode 0 with a
unicode payload got Colemak's "a" in place of the character it sent.

Telling a person's key from a process's: a session tap sees the poster's pid in
`.eventSourceUnixProcessID` on every posted event, including one posted at
`.cghidEventTap` from a `.hidSystemState` source (measured with a listen-only tap:
pid read back equal to the poster's). Keyboards, Karabiner-style virtual HID
included, arrive with 0. So both remaps now run only on pid 0, and a synthetic
⌘ + keycode 9 pasted in TextEdit after the change. Not usable on the IMKit path:
Chromium/Electron hand real keys to the input method stamped with VTX's own pid.

## A wedged ⌃Space switcher left TIS answering differently per process — 2026-11-18

Symptom: input source could not be switched (stuck on ABC). After that was cleared,
the menu and the actual typing disagreed, first one way and then the other: the menu
said ABC while keys came out on DH-Việt, then the menu said VTX Colemak while keys
came out QWERTY. Finder's rename field did not accept typing.

Measured: `TextInputSwitcher` (running since 08:15) showed the HUD on ⌃Space but
selected nothing, and ignored SIGTERM. It only exited on `kill -9`. VTX itself was
fine: one process, one LaunchServices registration, both modes `enabled=Y`, and
`TISSelectInputSource` from a script selected Colemak. After the kill, TIS answered
inconsistently from a shell: `TISCreateInputSourceList` returned nil, then 09:49
`TISCopyCurrentKeyboardInputSource` = vi-colemak, then 09:50 = ABC with neither VTX
mode found, while VTX kept receiving IMK `Set value for tag`. VTX decides whether to
remap (tap `imeActive`, IMK mode → pinned layout) from those TIS answers, so it
followed the wrong one each time.

Did NOT fix it: killing TextInputSwitcher and TextInputMenuAgent, restarting Finder
(its rename field did start accepting typing again), or restarting VTX. Fixed by
logout/login. Rule: when menu and typing disagree and the TIS reads from a shell
disagree with each other, stop changing VTX and log out. Nothing in VTX's code was at
fault.

## Chrome ignores AXManualAccessibility; its page tree needs AXEnhancedUserInterface — 2026-11-24

Symptom: on beartype.pages.dev (Chrome page content) the last letter of every test went
missing and the result was not saved. The debug log showed every `field-scan` in Chrome as
`roles=[no-focused-element]` and every key as `tap-emit mode=emptyReset`: the field detector
could not see the page, fell back to the omnibox strategy, and the page received the U+202F
dance on each keystroke.

Measured on Chrome 158.0.8127.37, macOS 27.2.1, from a trusted process:

- `AXManualAccessibility` read and write both return -25205 (attribute unsupported). The
  attribute is Electron's; Chrome never knew it. The poke VTX had relied on did nothing.
- App-scoped `AXFocusedUIElement` → -25212 (no value). Walking the focused window: 55
  elements, all toolbar, no `AXWebArea`.
- Write `AXEnhancedUserInterface = true` → returns -25208, but read-back is 1, and a few
  seconds later the window holds 131 elements including `AXWebArea`. The return code lies;
  read the value back.
- Write it back to false → tree gone at once (55 elements again). It must stay on.
- With it on, `field-scan` read `host=beartype.pages.dev roles=[AXTextArea→…→AXWebArea]`,
  321 keys went `tap-emit mode=backspace`, none `emptyReset`, and the last letter stopped
  disappearing.

Fix: `FocusedFieldDetector.ensureChromiumEnhancedUI` reads and, if needed, sets
`AXEnhancedUserInterface` on every field scan for Chromium bundles (detected by a
`<Name> Framework.framework` in `Contents/Frameworks`). Read-and-set every scan rather than
once per pid, because window managers flip the attribute around resizes. Known cost of the
attribute: Chrome runs its full accessibility mode, and window animations can change.
Google Docs / Sheets / Chrome Remote Desktop field detection depended on the same tree, so
it had been dead on this Chrome too.

## Knowing which keyboard sent a key: CGEvent cannot, IOHID can (2026-11-28)

> **Removed 2026-12-01.** The AULA right-⌥ media chord is gone from VTX
> (`MediaKeyChord.swift`, `HIDRightOptionWatcher` and their tests deleted). Volume and
> brightness now come from global shortcuts in the Mactimate app (xkhanhs/mactimate#65):
> ⇧⌘- / ⇧⌘= for brightness, ⌃⇧- / ⌃⇧= / ⌃⇧0 for volume, on every keyboard and with
> repeat while held. Right ⌥ + arrows is plain word jump on the AULA again. The notes below
> stay as the record of what was measured.

Right ⌥ + arrows/End on the AULA keyboard drove volume, brightness and mute
(`MediaKeyChord.swift`, since removed). It had been a Karabiner rule, but Karabiner's app bundle was found
emptied (`Contents/` only, "executable is missing") and its bundled restore tarball was
corrupt (`tar: Special header too large`), so nothing was being remapped at all.

The rule had to stay AULA-only: on the MacBook and on Klor/Corne, ⌥← / ⌥→ is word jump. A
`CGEvent` in the tap carries no device identity. `keyboardEventKeyboardType` is the layout
type, the same for the built-in keyboard and the AULA. What does work:

- An `IOHIDManager` matched on the AULA vendor/product (0x3554/0xfa09 2.4G receiver,
  0xfa07 Bluetooth), with input-value matching on usage 0x07/0xE6 (Right Alt). It only
  observes; nothing is seized. `IOHIDManagerOpen` returned `kIOReturnSuccess` without a new
  prompt, because VTX already holds the listen-event grant the tap uses.
- The tap then requires the right-⌥ device bit (`NX_DEVICERALTKEYMASK`, 0x40) in the flags
  AND the watcher saying an AULA right ⌥ is down. The arrow arrives many milliseconds after
  the modifier, so there is no ordering race between the HID callback and the tap.
- The AULA's Fn never reaches the Mac (the firmware consumes it), so it cannot be the hold key.

The media keys are posted as `NSSystemDefined` subtype 8 events with `NX_KEYTYPE_*` and
empty modifier flags. With ⌥ in the flags macOS opens Sound/Displays settings instead.
