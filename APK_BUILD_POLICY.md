# Love Story — APK Build & Auto-Update Policy (Bắt buộc cho AI)

> **Mục đích:** Mọi AI khi được yêu cầu chỉnh sửa app, kho game, hoặc đóng gói (build) APK mới trong thư mục này **BẮT BUỘC** tuân thủ đúng quy trình dưới đây để tính năng **tự động cập nhật APK (`29s6/apkupdate`)** và **tự động đồng bộ Kho Game offline (`29s6/ptan`)** hoạt động chính xác, không bị lỗi cài đè.

---

## 1. Cấu trúc thư mục chuẩn (Không tạo file rác)

- `index.html` — Giao diện chính + logic kiểm tra cập nhật APK/Game (upload lên `29s6/ptan` nhánh `main`).
- `games.html` — Kho game HTML5 offline/online (upload lên `29s6/ptan` nhánh `main`).
- `LoveStory-v4.9-WebView-FCM-signed_src/` — Mã nguồn `apktool` đã giải mã của APK (bao gồm `smali/`, `AndroidManifest.xml`, `apktool.yml`, `assets/games.html`).
- `apk-tools/` — Bộ công cụ build & ký APK di động (`jdk/`, `apktool.jar`, `uber-apk-signer.jar`, `apk-build-sign.bat`).
- `LoveStory-v<X.Y>-aligned-debugSigned.apk` — File APK thành phẩm mới nhất (upload lên `29s6/apkupdate` nhánh `main`).

**Cấm:** Không tạo thêm file `.html`, `.txt`, `.tmp` rác ở thư mục gốc. Sau khi build xong phải xóa ngay file `*-unsigned.apk` và `*.idsig`.

---

## 2. Quy tắc tăng Version (BẮT BUỘC trước khi build)

Hệ thống tự động cập nhật trong `index.html` đọc trực tiếp danh sách file `.apk` trên nhánh `main` của repo `29s6/apkupdate` (`extractApkVer(name)`), và Android kiểm tra `versionCode` khi cài đè. Vì vậy **mỗi lần build APK mới, AI PHẢI thực hiện đủ 3 bước sau:**

1. **Kiểm tra version hiện tại** trong `LoveStory-v4.9-WebView-FCM-signed_src/apktool.yml`:
   ```yaml
   versionInfo:
     versionCode: 50
     versionName: 5.0
   ```
2. **Tăng version bắt buộc:**
   - `versionCode`: **luôn tăng ít nhất `+1`** (ví dụ: `50` → `51` → `52`).
   - `versionName`: **tăng theo dạng `X.Y` hoặc `X.Y.Z`** (ví dụ: `5.0` → `5.1` → `5.2`).
3. **Đặt tên file APK đầu ra khớp `versionName`:**
   - Khi gọi `apktool`, đặt output unsigned là `LoveStory-v<versionName>-unsigned.apk`.
   - Sau khi `uber-apk-signer.jar` ký xong, file thành phẩm sẽ có tên chuẩn:
     **`LoveStory-v<versionName>-aligned-debugSigned.apk`** (ví dụ: `LoveStory-v5.1-aligned-debugSigned.apk`).
   - **Lý do:** `index.html` tách chuỗi `v<X.Y>` từ chính tên file trên GitHub (`29s6/apkupdate`) để so sánh với `versionName` đang cài trên điện thoại và hiển thị thông báo cập nhật.

### Quy tắc version cho `games.html`
- Bất cứ khi nào chỉnh sửa `games.html`:
  1. Tăng `<meta name="games-version" content="YYYY.MM.DD.N">` ở phần `<head>` của `games.html` (ví dụ `2026.11.28.1` → `2026.11.28.2`).
  2. **Copy đè** `games.html` vào `LoveStory-v4.9-WebView-FCM-signed_src/assets/games.html` và kiểm tra hash 2 file trùng nhau 100%.

---

## 3. Quy tắc Build & Ký APK (Không làm hỏng cài đè)

- **Lệnh build & sign chuẩn** (chạy từ PowerShell tại thư mục gốc):
  ```powershell
  & ".\apk-tools\apk-build-sign.bat" ".\LoveStory-v4.9-WebView-FCM-signed_src" ".\LoveStory-v<versionName>-unsigned.apk"
  ```
- **Giữ nguyên Keystore:** Tiếp tục ký bằng `apk-build-sign.bat` (debug key của `uber-apk-signer.jar`, đồng nhất từ bản `v5.0` trở đi) để Android cho phép **cài đè trực tiếp không cần gỡ app**. Nếu đổi keystore khác (ví dụ chuyển sang `lovestory-release.jks`), phải cảnh báo rõ cho người dùng trước vì Android sẽ từ chối cài đè.
- **Không làm hỏng các tính năng Native đã tích hợp trong `smali/`:**
  - `MainActivity.smali`: Giữ `setStatusBarColor(0)`, `setNavigationBarColor(0)`, `FrameLayout` nền `#FFFFFF` (`-0x1`), `GamesUpdater.startSync(this)`, và `handleAppBack(true)` ở `onBackPressed`.
  - `MainActivity$2.smali`: Giữ `GamesUpdater.intercept(...)` trước `val$assetLoader` và fallback offline trỏ về `https://appassets.androidplatform.net/assets/games.html`.
  - `GamesUpdater.smali`: Giữ cơ chế `ETag` (`If-None-Match`), tải nguyên tử `games_cached.tmp` → `games_cached.html`, và tải APK qua `FileProvider` (`vn.lovestory.app.fileprovider`).
  - `AndroidManifest.xml`: Giữ quyền `REQUEST_INSTALL_PACKAGES` và `<provider>` `androidx.core.content.FileProvider`.

---

## 4. Kiểm tra bắt buộc sau khi Build

1. Đảm bảo `apktool` và `uber-apk-signer` trả về `EXIT=0`, có `zipalign verified` và `signature verified [v2, v3]`.
2. Nếu có sửa `index.html` hoặc `games.html`, chạy kiểm tra headless Edge (`--headless --dump-dom`) đảm bảo không có lỗi JS (`errs: []`).
3. Xóa các file tạm sinh ra trong lúc build (`LoveStory-v*-unsigned.apk`, `*.idsig`, và các bản APK cũ hơn nếu người dùng yêu cầu dọn dẹp).

---

## 5. Checklist bàn giao cho người dùng upload lên GitHub

Sau mỗi lần build xong, AI **phải** ghi rõ cuối câu trả lời cho người dùng biết cần upload file nào:
1. **Repo `29s6/ptan` (nhánh `main`):** upload `index.html` và/hoặc `games.html` (nếu có thay đổi).
2. **Repo `29s6/apkupdate` (nhánh `main`):** upload file `LoveStory-v<versionName>-aligned-debugSigned.apk` mới nhất.
