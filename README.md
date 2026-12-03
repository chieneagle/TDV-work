# Sổ tay trình dược viên – bản độc lập

Ứng dụng web cài được lên điện thoại (PWA), chạy không cần Claude và không cần mạng sau lần mở đầu.

- Dữ liệu (khách hàng, lịch trình, ghi chú, các file Excel đã tải lên) **chỉ lưu trên thiết bị đang dùng**, không gửi đi đâu.
- Kho mã nguồn này **không chứa dữ liệu** của bạn.
- Chuyển dữ liệu giữa các máy, hoặc giữa bản này và bản trong Claude: tab **Tổng hợp → Sao lưu dữ liệu**.

## Các file
| File | Vai trò |
|---|---|
| `index.html` | Ứng dụng |
| `xlsx.full.min.js` | Thư viện đọc Excel (SheetJS) |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | Cho phép cài lên màn hình chính và chạy không cần mạng |
