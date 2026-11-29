# Love Story: hướng dẫn cho AI / người build APK và cập nhật server

> Đọc hết file này trước khi đụng vào code. Mọi đường dẫn đều **tương đối từ thư mục gốc workspace** (thư mục chứa file này). Không hardcode `C:\Users\...`.
> Máy dev là Windows và dùng PowerShell. Máy **không có git**: repo được tải về dạng zip, còn người dùng tự upload file lên GitHub bằng tay.

---

## 1. Tổng quan hệ thống

| Thành phần | Ở đâu | Vai trò |
|---|---|---|
| Web app | repo `29s6/ptan` (GitHub Pages: `https://29s6.github.io/ptan/`) | `index.html` là toàn bộ app (feed, chat, kỷ niệm, cài đặt, **UI kiểm tra cập nhật**). `games.html` là kho game. |
| Server cập nhật APK | repo `29s6/apkupdate`, nhánh `main` | Chỉ chứa file `.apk`. **Tên file quyết định version** mà web/app nhìn thấy. |
| App Android `vn.lovestory.app` | build từ `./LoveStory-apk-src/` | Một WebView mở `https://29s6.github.io/ptan/`, có `AndroidBridge` cho JS gọi. Khi mất mạng thì mở `assets/games.html` offline. |

App **không chứa sẵn `index.html`**. Sửa giao diện hay logic web chỉ cần upload `index.html` lên `29s6/ptan`, không cần build APK. Chỉ build APK khi sửa phần native (smali, manifest, resources, `assets/games.html`).

### Cấu trúc thư mục

```
./AGENTS.md                  ← file này (CLAUDE.md trỏ về đây)
./ptan/                      ← bản sao repo 29s6/ptan
    index.html               ← web app (~840 KB; JS chính bị minify trên 1 dòng rất dài)
    games.html               ← kho game; có <meta name="games-version" content="YYYY.MM.DD.N">
    firebase-messaging-sw.js, google-services.json, icon-192.png
./apkupdate/                 ← bản sao repo 29s6/apkupdate
    APK_BUILD_POLICY.md      ← bản sao của file này, nằm trên repo
    LoveStory-v<X.Y>-aligned-debugSigned.apk
./LoveStory-apk-src/         ← project apktool đã giải nén (smali/, res/, assets/, AndroidManifest.xml, apktool.yml)
./apk-tools/                 ← bộ công cụ portable (KHÔNG có trên git, cài bằng setup-tools.bat)
    jdk/                     ← Temurin JDK 21
    apktool.jar              ← apktool 3.0.3
    uber-apk-signer.jar      ← uber-apk-signer 1.3.0 (zipalign + ký v1/v2/v3)
    setup-tools.bat/.ps1     ← tải lại tools nếu thiếu (có kiểm tra SHA-256)
    apk-decode.bat           ← giải nén APK → ./LoveStory-apk-src
    apk-build-sign.bat/.ps1  ← kiểm tra smali → build → zipalign → ký → verify
    check-smali-regs.ps1     ← quét lỗi thanh ghi smali (xem mục 5)
```

Nếu sang máy mới mà chưa có `apk-tools/` hoặc `LoveStory-apk-src/`, làm như sau:
```powershell
.\apk-tools\setup-tools.bat
.\apk-tools\apk-decode.bat .\apkupdate\LoveStory-v<bản mới nhất>-aligned-debugSigned.apk
```
(Cần có sẵn các file script trong `apk-tools/`. Nếu không có, xem nội dung ở mục 8.)

---

## 2. Logic kiểm tra cập nhật hoạt động thế nào

Code nằm trong `ptan/index.html`, gồm các hàm `parseVerNum`, `extractApkVer`, `checkApkUpdate`, `downloadApkNow` và `checkGamesUpdateUI`.

1. **Version hiện tại:**
   - Trong app thì lấy từ `AndroidBridge.getAppVersionInfo()`, trả về `{"code":51,"name":"5.1"}` (đọc từ PackageManager).
   - Trên web thì không có bridge.
2. **Version trên server**, thử lần lượt:
   1. `https://api.github.com/repos/29s6/apkupdate/contents/`: lọc file `*.apk`, lấy số version trong tên file bằng regex `v?(\d+\.\d+(?:\.\d+)?)`, rồi chọn số lớn nhất. **Đây là nguồn chính.**
   2. `releases/latest` của repo đó (hiện không dùng).
   3. `https://raw.githubusercontent.com/29s6/apkupdate/main/version.json` (hiện không có).
3. **So sánh:**
   - Trong app: nếu `parseVerNum(server) > parseVerNum(hiện tại)` thì hiện "Có bản mới", tải APK qua `AndroidBridge.downloadAndInstallApk(url)` rồi mở trình cài đặt hệ thống qua FileProvider.
   - Trên web: không so sánh, chỉ hiện "Bản APK mới nhất trên server: vX.Y" kèm nút tải.
4. Mỗi lần mở, app tự kiểm tra ngầm sau 3,5 giây (`checkApkUpdate(true)`).

Hệ quả:
- **Tên file APK bắt buộc chứa `v<versionName>`** (ví dụ `LoveStory-v5.2-aligned-debugSigned.apk`) và số đó phải **lớn hơn** bản đang cài. Không có số trong tên thì web/app không nhận ra version.
- `parseVerNum` tính `major*10000 + minor*100 + patch`, nên minor/patch phải nhỏ hơn 100.
- GitHub API không đăng nhập chỉ cho 60 lần/giờ mỗi IP. Hết lượt thì UI báo "Chưa thấy file .apk…", đó không phải lỗi code.

Kho game offline: `GamesUpdater` (native) tải `https://29s6.github.io/ptan/games.html` (dùng ETag), lưu vào `files/games_cached.html` và đọc version từ thẻ meta `games-version`. Sửa `games.html` rồi upload lên `29s6/ptan` là app tự đồng bộ, không cần build APK.

---

## 3. Quy trình phát hành APK mới (làm đúng thứ tự)

1. **Sửa code native** trong `./LoveStory-apk-src/` nếu cần.
2. **Tăng version** trong `./LoveStory-apk-src/apktool.yml`, mục `versionInfo`:
   - `versionCode`: luôn `+1` (ví dụ 51 → 52). Android từ chối cài đè nếu code không tăng.
   - `versionName`: tăng `X.Y` (ví dụ 5.1 → 5.2). Đây là số web/app đọc từ tên file.
3. **Nếu có sửa `games.html`:**
   - Tăng `<meta name="games-version" content="YYYY.MM.DD.N">` trong `./ptan/games.html`.
   - Copy đè sang `./LoveStory-apk-src/assets/games.html` và kiểm tra SHA-256 hai file trùng nhau.
   - Nên cập nhật luôn chuỗi version mặc định `"2026.11.28.1"` trong `smali/vn/lovestory/app/GamesUpdater.smali`. Chuỗi này xuất hiện 2 chỗ, trong `getGamesVersion` và `runGamesSync`.
4. **Build và ký:**
   ```powershell
   .\apk-tools\apk-build-sign.bat
   ```
   Script sẽ:
   - đọc version từ `apktool.yml`;
   - chạy `check-smali-regs.ps1` và dừng nếu có lỗi;
   - chạy `apktool b -f`;
   - chạy uber-apk-signer;
   - xuất ra `./LoveStory-v<X.Y>-aligned-debugSigned.apk`;
   - xoá file `-unsigned` và `.idsig`;
   - verify lại.
5. **Kiểm tra output bắt buộc phải có:**
   - `zipalign verified`
   - `signature verified [v2, v3]`
   - `SHA256: 1e08a903aef9c3a721510b64ec764d01d3d094eb954161b62544ea8f187b5953`. Đây là chứng chỉ đang dùng; khác chuỗi này thì **không được** giao file.
   - Giải nén lại file vừa build để chắc version đã vào:
     ```powershell
     & .\apk-tools\jdk\bin\java.exe -jar .\apk-tools\apktool.jar d -f -s .\LoveStory-v<X.Y>-aligned-debugSigned.apk -o $env:TEMP\verify-apk
     Get-Content $env:TEMP\verify-apk\apktool.yml | Select-String 'version(Code|Name)'
     ```
6. **Bàn giao cho người dùng upload:**
   - **`29s6/apkupdate` (main):** file `LoveStory-v<X.Y>-aligned-debugSigned.apk`. Có thể xoá file cũ trên repo; nếu giữ thì code vẫn chọn số lớn nhất.
   - **`29s6/ptan` (main):** `index.html` và `games.html` nếu có sửa.
   - Copy file APK mới vào `./apkupdate/` và xoá bản cũ ở thư mục gốc, để thư mục gốc chỉ giữ một APK thành phẩm.

---

## 4. Ký APK: KHÔNG ĐƯỢC ĐỔI KEY

- Mọi bản hiện tại (v5.0, v5.1) đều ký bằng **debug key nhúng sẵn trong uber-apk-signer 1.3.0** (`CN=Android Debug`, SHA256 `1e08a903…5953`). Key này cố định, máy nào chạy uber-apk-signer cũng ra cùng key.
- **Bắt buộc ký bằng uber-apk-signer ở chế độ debug mặc định**, tức là `apk-build-sign.bat` khi không có biến `KS_*`.
  - **Không** dùng `~/.android/debug.keystore` của Android Studio, cũng **không** dùng `apksigner` với key khác.
  - Khác key thì Android chặn cài đè, người dùng phải gỡ app và mất dữ liệu đăng nhập/PIN đã lưu.
- Muốn chuyển sang keystore release (`./apk-tools/lovestory-release.jks`, để Play Protect ít cảnh báo hơn) thì phải được người dùng đồng ý trước, vì:
  - người dùng phải gỡ app và cài lại một lần;
  - sau đó **mãi mãi** phải dùng keystore đó;
  - mật khẩu lấy từ biến môi trường `KS_ALIAS`, `KS_PASS`, `KS_KEY_PASS`. Không ghi mật khẩu vào file. Script tự ký release khi có đủ file `.jks` và các biến này.

---

## 5. Bẫy đã gặp (đọc kỹ)

1. **Lỗi thanh ghi smali làm app văng ngay khi mở.** Đây là lỗi của v5.0, đã sửa ở v5.1.
   - Trong `GamesUpdater.getGamesVersion`, hàm khai báo `.locals 2` với 1 tham số nhưng lại dùng `p1`.
   - apktool vẫn build "thành công", nhưng Android từ chối cả class `GamesUpdater` (VerifyError). Mà `MainActivity.onCreate` gọi `GamesUpdater.startSync`, nên app văng liên tục.
   - Quy tắc: trong một method có `N = .locals` và `I` = số thanh ghi tham số (`this` tính 1; `J`/`D` tính 2) thì chỉ được dùng `v0..v(N+I-1)` và `p0..p(I-1)`. Cần thêm thanh ghi thì **tăng `.locals`**.
   - `apk-build-sign.ps1` đã tự chạy `check-smali-regs.ps1`. Có thể chạy tay:
     ```powershell
     powershell -ExecutionPolicy Bypass -File .\apk-tools\check-smali-regs.ps1
     ```
2. **apktool dùng cache nên bỏ qua version mới.** Không có `-f` thì apktool báo "resources have not changed" và giữ manifest cũ, ra file tên v5.1 nhưng bên trong vẫn code 50. Script đã dùng `apktool b -f`; nếu tự gõ lệnh thì **phải có `-f`**.
3. **WebView renderer chết.** Từ v5.1, `MainActivity$2.onRenderProcessGone` gọi `recreate()` và trả `true`, để app không bị kill khi renderer hết RAM. Giữ nguyên method này.
4. **Hook smali cốt lõi, không được làm mất:**
   - `GamesUpdater.smali`: sync game offline, tải và cài APK, `getAppVersionInfo`.
   - `MainActivity.smali`: `setStatusBarColor(0)`, `GamesUpdater.startSync`, `onBackPressed` gọi `window.handleAppBack`.
   - `MainActivity$2.smali`: `shouldInterceptRequest` gọi `GamesUpdater.intercept`, cùng `onRenderProcessGone`.
   - `MainActivity$Bridge.smali`: toàn bộ method `@JavascriptInterface` (`savePin`, `getSavedPin`, `clearPin`, `getAppVersionInfo`, `getGamesVersion`, `checkGamesUpdate`, `downloadAndInstallApk`, `pushNotification`, `promptExitOrLogout`, `retryOnline`, `tokenRegistrationFinished`).
   - Các method Bridge chạy trên thread JavaBridge. Đụng vào WebView hay UI thì phải qua `runOnUiThread` hoặc `web.post(...)`, giống code hiện có.
5. **Checklist để qua Google Play Protect:**
   - Giữ `targetSdkVersion` từ 34 trở lên.
   - Mọi component trong manifest khai báo `android:exported`.
   - Giữ `android:usesCleartextTraffic="false"`.
   - Chỉ dùng các quyền: `INTERNET`, `ACCESS_NETWORK_STATE`, `POST_NOTIFICATIONS`, `WAKE_LOCK`, `REQUEST_INSTALL_PACKAGES` (cùng các quyền của Firebase). Không thêm quyền nhạy cảm.
   - Không nạp mã động (`DexClassLoader`, tải `.dex`/`.so`).

---

## 6. Sửa và test web (`ptan/index.html`)

- JS chính nằm gần như trên **một dòng minify rất dài** (dòng `<script>function _secVal(...`, khoảng 210 KB). Muốn sửa thì dùng Edit/thay chuỗi theo một đoạn duy nhất, đừng format lại cả file.
- Phần CSS và runtime UI có xuống dòng bình thường (`<style id="lucian-uxui-system">`, `<script id="lucian-uxui-runtime">`).
- Chạy thử ở localhost bằng `jwebserver` trong JDK:
  ```powershell
  & .\apk-tools\jdk\bin\jwebserver.exe -p 8765 -d "$PWD\ptan"
  ```
  - Mở `http://localhost:8765/` và gọi thẳng `await checkApkUpdate()` trong console để test.
  - Lỗi Firestore `permission-denied` khi chạy ở localhost là bình thường.
- Muốn giả lập app thì đặt `window.AndroidBridge = { getAppVersionInfo: () => '{"name":"5.1","code":51}' }` trước khi gọi.

---

## 7. Debug khi app trên điện thoại lỗi

- Cách chắc chắn nhất là lấy logcat. Cần cài Android platform-tools và bật USB debugging:
  ```powershell
  adb logcat -s AndroidRuntime:E LoveStoryPush:W chromium:E
  ```
  Tìm `FATAL EXCEPTION`, `VerifyError` hoặc `Render process`.
- Không có logcat thì chạy `check-smali-regs.ps1` và đọc lại các file smali đã sửa.

---

## 8. Lịch sử phiên bản

| Version | Code | Ghi chú |
|---|---|---|
| 5.0 | 50 | Bản gốc. **Văng liên tục khi mở** do lỗi thanh ghi trong `GamesUpdater.getGamesVersion`. |
| 5.1 | 51 | Sửa lỗi văng (`.locals 3`, dùng `v2` thay `p1`). Thêm `onRenderProcessGone` → `recreate()`. Cùng chữ ký với v5.0, cài đè được. Người dùng v5.0 phải tải về **cài tay** một lần, vì v5.0 văng trước khi kịp tự cập nhật. |

Web (`index.html`), cùng đợt với 5.1:
- Bản web hiện "Bản APK mới nhất trên server: vX.Y" kèm nút tải, thay vì so với version gán cứng 5.0.
- Sửa thẻ `</div>` thiếu làm mục Cài đặt 04 bị lồng vào mục 03.

Thêm dòng mới vào bảng này mỗi lần phát hành.

Nếu thư mục `apk-tools/` bị mất hết script: bộ công cụ gồm Temurin JDK 21.0.13.1+2 (Windows x64 zip), apktool 3.0.3 và uber-apk-signer 1.3.0 (link và SHA-256 ở `setup-tools.ps1` trên máy cũ). Lệnh tối thiểu:
```powershell
& .\apk-tools\jdk\bin\java.exe -jar .\apk-tools\apktool.jar b -f .\LoveStory-apk-src -o .\LoveStory-v<X.Y>-unsigned.apk
& .\apk-tools\jdk\bin\java.exe -jar .\apk-tools\uber-apk-signer.jar -a .\LoveStory-v<X.Y>-unsigned.apk --allowResign --overwrite
# rồi đổi tên thành LoveStory-v<X.Y>-aligned-debugSigned.apk
```

---

## 9. Lưu ý bảo mật (biết để không làm tệ thêm)

- Mã PIN trong `index.html` chỉ được làm rối bằng XOR (`_secVal`, key `love_ptan_2026`), ai đọc source cũng giải ra được. Kiểm tra PIN chỉ diễn ra phía trình duyệt, còn Firebase thì đăng nhập ẩn danh. Dữ liệu có riêng tư hay không là nhờ Firestore Security Rules.
- Không commit mật khẩu keystore hay token vào bất kỳ file nào.
