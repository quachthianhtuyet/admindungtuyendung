# App Quản Trị - Dung Tuyển Dụng KCN Châu Sơn (iPhone & Android)

## 1. Cách cài đặt nhanh (PWA - Miễn phí, không cần duyệt Store)
1. Upload thư mục này lên GitHub Pages / Netlify / Vercel / VPS HTTPS (cùng domain với trang công nhân để đồng bộ mượt nhất).
2. **Trên Android (Chrome):** Mở link `admin.html?server=1` → bấm nút **Tải App** hoặc menu `⋮` → **Cài đặt ứng dụng**.
3. **Trên iPhone (Safari):** Mở link `admin.html?server=1` → bấm **Chia sẻ** → **Thêm vào MH chính**.

## 2. Cách đóng gói thành file cài đặt gốc (.IPA / .AAB / .APK)
1. Cài Node.js, tạo dự án Capacitor:
   `npm init -y && npm install @capacitor/core @capacitor/cli`
2. Copy `capacitor.config.json` và đưa `admin.html`, `manifest.json`, `sw.js` vào thư mục `www/`.
3. Chạy:
   `npx cap add android && npx cap add ios`
   Mở Android Studio để build APK/AAB hoặc Xcode (macOS) để build IPA.

Mật khẩu quản trị mặc định: `0983269060` (Chị Nguyễn Dung).
