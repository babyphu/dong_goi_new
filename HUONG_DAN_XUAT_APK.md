# Hướng Dẫn Đóng Gói Ứng Dụng "Vẽ Kỹ Thuật 3 Hình Chiếu" Thành File `.apk`

Gói mã nguồn này đã được cấu hình sẵn toàn bộ (mã nguồn Android WebView 100% Offline, biểu tượng ứng dụng 3D nhiều độ phân giải, cầu nối lưu file SVG/PNG trực tiếp vào thư mục `Downloads` của điện thoại, và cấu hình build tự động).

---

## Cách 1: Xuất file `.apk` tự động trên đám mây qua GitHub (Không cần cài Android Studio)

1. Tạo một repository mới (Public hoặc Private) trên **GitHub.com**.
2. Giải nén file `.zip` này và tải toàn bộ các thư mục/tệp bên trong (`.github`, `app`, `build.gradle`, `settings.gradle`, `gradle.properties`) lên repository đó.
3. Mở tab **Actions** trên GitHub -> chọn workflow **Build Android APK** -> bấm **Run workflow** (hoặc hệ thống sẽ tự chạy ngay sau khi push).
4. Chờ khoảng 1–2 phút, tải mục **Artifacts -> VeKyThuat3HinhChieu-THCS-LeNgocHan-APK**, giải nén sẽ nhận được file `app-debug.apk` để cài trực tiếp lên điện thoại Android.

---

## Cách 2: Biên dịch trực tiếp bằng Android Studio trên máy tính

1. Giải nén file `.zip` vào một thư mục (ví dụ: `D:\VeKyThuat3HinhChieu`).
2. Mở **Android Studio** -> chọn **Open** -> trỏ tới thư mục vừa giải nén.
3. Đợi Gradle đồng bộ xong, chọn menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. File `.apk` hoàn chỉnh sẽ nằm tại: `app/build/outputs/apk/debug/app-debug.apk`.

---

## Cách 3: Đóng gói nhanh qua Website 2 APK Builder (Windows) hoặc cài dạng PWA

- Trong thư mục `pwa_offline_bundle/` đã có sẵn `index.html`, `manifest.json`, `sw.js` và bộ icon `192x192`, `512x512`.
- **Dùng Website 2 APK Builder (Windows):** Chọn *Local HTML Website*, trỏ tới thư mục `pwa_offline_bundle/`, đặt tên ứng dụng là `Vẽ Kỹ Thuật 3 Hình Chiếu` rồi bấm **Generate APK**.
- **Cài trực tiếp trên điện thoại không cần APK (PWA):** Đưa thư mục `pwa_offline_bundle/` lên host tĩnh (GitHub Pages / Netlify), mở bằng Chrome trên Android -> chọn **Thêm vào màn hình chính (Install App)** để dùng như ứng dụng độc lập 100% offline.
