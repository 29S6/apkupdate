# Love Story — Standard APK Build, Signing & Auto-Update Policy

> **Dành cho mọi AI Assistant & mọi máy tính / hệ điều hành:**
> Luôn dùng **đường dẫn tương đối** tính từ thư mục gốc workspace (`.`). Không bao giờ hardcode đường dẫn tuyệt đối của một máy cụ thể (`C:\Users\...`).

---

## 1. Cấu trúc thư mục chuẩn (Portable)

- `./index.html` — Web app chính + UI kiểm tra cập nhật (upload lên `29s6/ptan`, nhánh `main`).
- `./games.html` — Kho game HTML5 online/offline (upload lên `29s6/ptan`, nhánh `main`).
- `./LoveStory-apk-src/` — Project `apktool` đã giải mã (`smali/`, `AndroidManifest.xml`, `apktool.yml`, `assets/games.html`, `res/`).
- `./apk-tools/` — Bộ công cụ build & ký APK di động (`jdk/`, `apktool.jar`, `uber-apk-signer.jar`, `lovestory-release.jks`, `apk-build-sign.bat`).
- `./LoveStory-v<X.Y>-release-signed.apk` (hoặc `LoveStory-v<X.Y>-aligned-debugSigned.apk` nếu dùng debug) — File APK thành phẩm duy nhất giữ lại ở thư mục gốc.

**Quy tắc dọn dẹp:** Không tạo file `.html`/`.txt`/`.tmp` rác ở thư mục gốc. Sau khi ký xong, xóa hết `*-unsigned.apk` và `*.idsig`.

---

## 2. Quy tắc tăng Version (BẮT BUỘC trước khi build)

`index.html` kiểm tra bản APK mới trực tiếp từ nhánh `main` của repo `29s6/apkupdate` bằng cách tách số version từ tên file `.apk` (`extractApkVer`), còn Android kiểm tra `versionCode` khi cài đè:

1. Mở `./LoveStory-apk-src/apktool.yml`, kiểm tra `versionInfo`:
   - `versionCode`: **luôn tăng ít nhất `+1`** (ví dụ: `50` → `51` → `52`).
   - `versionName`: **tăng tuần tự `X.Y`** (ví dụ: `5.0` → `5.1` → `5.2`).
2. Nếu có chỉnh sửa `./games.html`:
   - Tăng `<meta name="games-version" content="YYYY.MM.DD.N">` ở `<head>`.
   - Copy đè `./games.html` → `./LoveStory-apk-src/assets/games.html` (xác nhận SHA-256 2 file trùng nhau).
3. Đặt tên file APK thành phẩm **bắt buộc chứa `v<versionName>`**, ví dụ:
   - `LoveStory-v5.1-release-signed.apk`

---

## 3. Quy tắc Ký (Signing) & Vượt Kiểm Duyệt Google Play Protect

> **NGUYÊN TẮC SỐ 1:** Mọi máy tính và mọi AI **PHẢI dùng chung 1 Keystore cố định** (`./apk-tools/lovestory-release.jks`) và **tuyệt đối không đổi keystore giữa các phiên bản**.
> - Lý do 1: Khác keystore = Android chặn **cài đè (update)**.
> - Lý do 2: Dùng debug keystore (`CN=Android Debug`) rất dễ bị **Google Play Protect** cảnh báo *"Nhà phát triển không xác định / Ứng dụng có hại"*.

### Lệnh Build & Sign chuẩn (Cross-platform, tính từ thư mục gốc `.`)

1. **Build APK bằng `apktool`:**
   - Windows (dùng JDK đi kèm `./apk-tools/jdk`):
     ```powershell
     & ".\apk-tools\jdk\bin\java.exe" -jar ".\apk-tools\apktool.jar" b ".\LoveStory-apk-src" -o ".\LoveStory-v<X.Y>-unsigned.apk"
     ```
   - macOS / Linux (dùng `java` trong `PATH` hoặc `JAVA_HOME`):
     ```sh
     java -jar ./apk-tools/apktool.jar b ./LoveStory-apk-src -o ./LoveStory-v<X.Y>-unsigned.apk
     ```

2. **Zipalign & Ký bằng Release Keystore chung (`uber-apk-signer.jar` hỗ trợ v1 + v2 + v3):**
   - Trước khi ký Release, **hỏi người dùng alias & mật khẩu** (hoặc đọc từ biến môi trường `KS_ALIAS`, `KS_PASS`, `KS_KEY_PASS` — **KHÔNG** ghi mật khẩu plaintext vào file git/repo):
     ```powershell
     & ".\apk-tools\jdk\bin\java.exe" -jar ".\apk-tools\uber-apk-signer.jar" `
       -a ".\LoveStory-v<X.Y>-unsigned.apk" `
       --ks ".\apk-tools\lovestory-release.jks" `
       --ksAlias "$env:KS_ALIAS" `
       --ksPass "$env:KS_PASS" `
       --ksKeyPass "$env:KS_KEY_PASS"
     ```
   - Đổi tên file đã ký thành `LoveStory-v<X.Y>-release-signed.apk`.
   - Kiểm tra output bắt buộc phải có: `zipalign verified` và `signature verified [v2, v3]`.
   - *(Chỉ dùng debug signing khi người dùng chưa cung cấp mật khẩu keystore và đã xác nhận chấp nhận cài mới thay vì cài đè).*

### Checklist vệ sinh để vượt Google Play Protect
- **Target SDK & Exported:** Giữ `targetSdkVersion: 34` trở lên trong `apktool.yml`; mọi `<activity>`, `<service>`, `<receiver>`, `<provider>` trong `AndroidManifest.xml` phải khai báo rõ `android:exported`.
- **Quyền tối giản:** Chỉ giữ các quyền thật sự dùng (`INTERNET`, `ACCESS_NETWORK_STATE`, `POST_NOTIFICATIONS`, `WAKE_LOCK`, `REQUEST_INSTALL_PACKAGES`). Không thêm quyền nhạy cảm (`READ_SMS`, `READ_CONTACTS`, `ACCESS_FINE_LOCATION`, `READ_CALL_LOG`...).
- **HTTPS thuần túy:** Giữ `android:usesCleartextTraffic="false"` trong `AndroidManifest.xml`.
- **Không nạp mã thực thi động:** Không dùng `DexClassLoader` hoặc tải `.dex`/`.so` từ internet. Chỉ tải HTML tĩnh (`games.html`) hoặc mở trình cài đặt hệ thống qua `FileProvider` (`vn.lovestory.app.fileprovider`).
- **Bảo vệ các hook Smali cốt lõi:** Không làm mất `GamesUpdater.smali`, `MainActivity.smali` (`setStatusBarColor(0)`, `startSync`, `handleAppBack`), và `MainActivity$2.smali` (`GamesUpdater.intercept`).

---

## 4. Kiểm tra & Bàn giao sau khi Build

1. Xác nhận `apktool b` và `uber-apk-signer.jar` thành công (`exit code 0`), đã `zipalign` và xác minh chữ ký `[v2, v3]`.
2. Nếu có sửa `index.html` / `games.html`, test bằng headless browser (Edge/Chrome `--headless --dump-dom`) đảm bảo `errs: []`.
3. Xóa file rác (`*-unsigned.apk`, `*.idsig`).
4. Báo rõ cho người dùng upload:
   - **Repo `29s6/ptan` (`main`):** `index.html`, `games.html` (nếu có sửa).
   - **Repo `29s6/apkupdate` (`main`):** `LoveStory-v<X.Y>-release-signed.apk`.
