# Hướng dẫn triển khai RoboCar RT Lab
## 1. Windows / macOS / Linux
Giải nén toàn bộ ZIP vào thư mục (ví dụ C:\ASELAB\RoboCar-RT-Lab). Mở `RoboCar_RT_Lab_Offline.html` để chạy ngay. Nếu muốn PWA đầy đủ, cài Node.js LTS từ https://nodejs.org/ và mở terminal trong thư mục.
```
node -v
npm test
npm start
```
Mở http://localhost:8080. Nếu cổng bận, PowerShell: `$env:PORT=8765; npm start`. macOS/Linux: `PORT=8765 npm start`. Web app không cần dependency ngoài. Chạy `npm run build` để tạo dist. Không mở trực tiếp www/index.html bằng file:// vì ES modules và service worker cần HTTP(S).

## 2. Web công khai — Netlify
Mở https://app.netlify.com/drop, đăng nhập, giải nén gói Web Deployment ZIP hoặc chạy `npm run build`, kéo thư mục `dist` (hoặc `www` chứa index.html) vào Netlify Drop. Đợi deploy status Published trong chính giao diện Netlify; lấy URL HTTPS được cấp. Khi thay đổi code, cập nhật version cache trong www/sw.js rồi build và tải lại. Không có URL live được tạo sẵn trong gói này.
## 3. GitHub Pages
Tạo repository mới (gợi ý `RoboCar-RT-Lab`) tại https://github.com/new, chọn public nếu muốn Pages công khai, không khởi tạo README để tránh xung đột. Mở terminal tại project:
```
git init -b main
git add .
git commit -m "ASELAB RoboCar RT Lab v1.0"
git remote add origin https://github.com/YOUR_USERNAME/RoboCar-RT-Lab.git
git push -u origin main
```
Thay YOUR_USERNAME bằng tài khoản thực. Trên repo chọn Settings → Pages → Build and deployment → Source: GitHub Actions. Chạy workflow Test and deploy Pages trong Actions nếu cần. Sau khi workflow thành công, mở URL do GitHub Pages cung cấp. Dự kiến https://YOUR_USERNAME.github.io/RoboCar-RT-Lab/ (không phải URL đã xác minh). Mọi đường dẫn tài nguyên tương đối, hỗ trợ project subpath. Nếu workflow không chạy vì quyền Actions/Pages, kiểm tra Settings, permissions, public visibility.
## 4. Android / iOS / desktop bằng PWA (khuyến nghị)
Sau khi host HTTPS, mở URL bằng Chrome Android hoặc Edge/Chrome desktop, menu → Install app/Add to Home screen nếu có. Trên iPhone mở Safari → Share → Add to Home Screen. Lần đầu cần tải online; sau khi cache đủ, có thể mở offline. PWA phụ thuộc browser/OS; cần thực nghiệm trên thiết bị. Không cần Play Store/App Store. Không mở URL localhost của PC trên điện thoại.
## 5. Native cross-platform với Capacitor
Cấu hình `capacitor.config.json` đã có appId `vn.aselab.robocarrtlab`, appName và webDir `www`. Dùng cùng major version cho tất cả các package Capacitor. Chọn phiên bản phù hợp Android Studio/Xcode theo https://capacitorjs.com/docs và các requirements của phiên bản đó; ví dụ dưới đây dùng major 7, không khẳng định là mới nhất:
```
npm install @capacitor/core@7 @capacitor/android@7 @capacitor/ios@7
npm install -D @capacitor/cli@7
npx cap add android
npx cap sync android
npx cap open android
```
Android: cài Android Studio, SDK, JDK phù hợp; mở emulator hoặc USB debugging; Run. Build APK/AAB qua Android Studio Build → Generate Signed Bundle/APK khi cần phát hành. Sau cập nhật source: `npx cap sync android`.

iOS: yêu cầu macOS, Xcode, công cụ signing và Apple ID/Developer account tùy cách phân phối. Trên Mac trong project:
```
npx cap add ios
npx cap sync ios
npx cap open ios
```
Chọn team signing, simulator hoặc thiết bị, Run. Archive/Distribute qua Xcode nếu cần TestFlight/App Store. Không build iOS bằng Windows. Thay icons native trong assets của Android/iOS nếu cần logo khi cài bản native; icon PWA không tự động thay icon native. Native wrapper dùng chính HTML/CSS/JS, không cần viết lại React Native. Android/iOS native chưa được build hoặc kiểm thử thiết bị trong lần bàn giao này. Không có APK/IPA ký sẵn.
## 6. Kiểm tra sau triển khai
- Mở 12 menu; Start, Pause, Step, Reset, thay cấu hình và chạy lại. Kiểm thử xuất JSON/CSV.
- Chrome DevTools Application → Manifest, Service Workers, Cache Storage; kiểm tra icon, scope, service worker activated. Sau lần tải online, bật Offline và refresh; không mất giao diện. Kiểm tra phiên bản cache khi cập nhật.
- Mở điện thoại, cài PWA, xoay màn hình; native kiểm tra Android/iOS riêng. Không dùng service worker để chứng minh đảm bảo deadline hard real-time.
