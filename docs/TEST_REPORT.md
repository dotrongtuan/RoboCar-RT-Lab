# Biên bản kiểm thử prototype 1.0
- Node.js v22.16.0: 16/16 automated tests PASS, 0 fail. `npm test` tái lập được. Build `npm run build` PASS. Syntax check app.mjs và engine.mjs PASS.
- Baseline 10.000 ms ảo EDF: 69% CPU busy; 0 deadline miss; 3.100 jobs hoàn tất; 200 DB commits; 99 video frames displayed (các giá trị đo từ model, seed 42). Xe không va chạm.
- Chromium headless: bản HTML độc lập được nạp trực tiếp; kiểm tra cả 12 menu, Start/Pause, A/B, batch, query result; không có JavaScript page error. Responsive viewport 390 px, scroll width 390 px.
- HTTP server trả 200 khi kiểm tra bằng Python. Chromium truy cập loopback HTTP bị chặn bởi chính sách môi trường (ERR_BLOCKED_BY_ADMINISTRATOR); chưa xác minh service worker offline install trên host thực. Chưa kiểm thử trên Android/iOS thật, chưa build/sign APK/IPA, chưa deploy public. File manifest/SW và config CI/CD được cung cấp để người dùng triển khai.
- Test suite không chứng minh toàn bộ thuật toán đúng trong mọi điều kiện. Xem MODEL.md để nhận biết phạm vi giản lược.
