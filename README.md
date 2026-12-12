# Quản lý công việc & KPI Chi đoàn 2026–2027

GitHub Pages (`docs/`, giao diện) → Apps Script Web App (`src/Code.gs`, API) → Google Sheet.
Đăng nhập bằng **email + mã PIN** (cột H và I của sheet `DM_NhanSu`). Sai PIN 5 lần bị khóa 15 phút.

Hướng dẫn cài đặt từng bước: xem tin nhắn hướng dẫn kèm theo, hoặc làm theo thứ tự:
1. Sheet `DM_NhanSu`: cột H = email Google, cột I = mã PIN (định dạng văn bản thuần).
2. Apps Script: dán `src/Code.gs` + `src/appsscript.json`, triển khai Ứng dụng web (Thực thi: Tôi, Truy cập: Bất kỳ ai).
3. `docs/config.js`: dán link `/exec`.
4. Push lên GitHub (repo public), Settings → Pages → Source: GitHub Actions.
