# RoboCar RT Lab 1.0 — ASELAB
Phòng thí nghiệm ảo ET6210: mô phỏng tính toán, RTOS, dữ liệu, mạng, video và điều khiển thời gian thực trong cùng đồng hồ ảo 1 ms. Bản prototype giáo dục, không phải hệ điều hành hard real-time hoặc mô hình robot đầy đủ.

## Chạy trực tiếp trên GitHub Pages

[![Mở RoboCar RT Lab](https://img.shields.io/badge/OPEN%20APP-RoboCar%20RT%20Lab-087f78?style=for-the-badge)](https://dotrongtuan.github.io/RoboCar-RT-Lab/)

**Live Web App:** [https://dotrongtuan.github.io/RoboCar-RT-Lab/](https://dotrongtuan.github.io/RoboCar-RT-Lab/)

Mở trên Chrome, Edge hoặc Safari; không cần tải mã nguồn, cài Node.js hoặc chạy máy chủ. Chọn **Start** để bắt đầu mô phỏng. Có thể cài PWA từ trình duyệt nếu được hỗ trợ. GitHub Pages triển khai tự động qua workflow `.github/workflows/pages.yml`; nếu chọn nguồn Branch main / (root), `index.html` tự chuyển đến `www/index.html`.

[Theo dõi CI/CD](https://github.com/dotrongtuan/RoboCar-RT-Lab/actions)

## Chạy ngay (offline/local)
- Mở `RoboCar_RT_Lab_Offline.html` bằng Chrome/Edge trên máy tính. Không cần Node, không cần internet. Lưu cấu hình có thể bị hạn chế bởi chính sách file:// của trình duyệt; xuất JSON để thay thế.
- Hoặc cài Node.js 20+ (khuyến nghị 22), mở Terminal tại thư mục dự án: `npm test`, `npm start`, vào http://localhost:8080. Không cần npm install cho Web.
- `npm run build` tạo thư mục dist; `node scripts/standalone.mjs` tạo lại HTML độc lập từ nguồn.
- Start/Pause/Step 1 ms/Reset; tốc độ 0.25×, 1×, 5×, 20×. Các thay đổi cấu hình yêu cầu Apply & Reset; Fault Injection cho phép thay đổi tức thời. Chạy 10 phút ảo tối đa mỗi lần. Save/Load sử dụng localStorage; JSON ghi cấu hình và kết quả, CSV lịch sử lấy mẫu 100 ms.

## Cấu trúc
```
www/                       Web App + PWA, triển khai static
  engine.mjs               Simulation core và 16 lab presets
  app.mjs                  12 màn hình + Canvas + export
  index.html, style.css    UI responsive, dark/light
  assets/                  Logo ASELAB (trích ảnh tham chiếu), icons
  manifest.webmanifest     Cấu hình PWA
  sw.js                    Cache offline
RoboCar_RT_Lab_Offline.html Bản chạy độc lập
server.mjs                 Local HTTP server (loopback)
scripts-build.mjs          Build static
scripts/standalone.mjs     Build single HTML
tests/engine.test.mjs      16 tests (Node.js)
.github/workflows/pages.yml GitHub Pages CI/CD
capacitor.config.json      Cấu hình gói Android/iOS
netlify.toml               Netlify static
 docs/                     Deployment, model, labs, test report
```
## Phạm vi
Có 7 scheduler, 8 task mặc định, 5 sensor mô hình, mutex/priority inheritance rút gọn, transaction 2PL/OCC/MVCC mô hình, data age, QoS, luồng video giả lập bằng payload, PI tốc độ và phanh, 8 nhóm lỗi, 16 lab presets, so sánh A/B, CSV/JSON, in PDF qua trình duyệt. Xem `docs/MODEL.md` để hiểu giới hạn; `docs/DEPLOYMENT.md` để triển khai và `docs/LABS.md` để thực hành. Không có backend, AI, hardware-in-the-loop, APK/IPA ký sẵn.
