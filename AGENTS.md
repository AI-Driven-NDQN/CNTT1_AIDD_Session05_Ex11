# AGENTS.md — Ứng dụng đặt phòng họp

## Stack & chạy cục bộ
- Frontend dùng **React 19** và **Vite 7** (`npm run dev`, cổng `5190`).
- Backend Node.js (`npm run server`), **cổng API là `5191`**. Vite proxy `/api` → `http://localhost:5191`.
- Xem dữ liệu lịch đặt phòng: `npm run show:bookings`.

## Quy tắc dữ liệu & API (bắt buộc)
- **Hủy lịch không xóa dòng**: chỉ cập nhật `cancelled_at` (ISO string). Truy vấn lịch đang hoạt động phải lọc `cancelled_at IS NULL`.
- **Không xóa phòng đã từng có lịch**: giữ nguyên bản ghi phòng trong bảng `rooms` để bảo toàn lịch sử đặt phòng.
- **Trùng giờ cùng phòng trả mã HTTP `409`**: kiểm tra cùng `room_id`, cùng `date`, `cancelled_at IS NULL`, giao khoảng `[start_time, end_time)`.

## Quy ước giao diện (bắt buộc)
- **Màu chính**: `#b3121b` (biến CSS `--primary` trong `src/styles.css`). Không dùng `#1d4ed8`.
- **Định dạng ngày**: hiển thị dạng `"Thứ Hai, 14/12"` (xem hàm `formatDate` trong `src/MyBookings.jsx`).
- **Xác nhận thao tác nguy hiểm**: **không dùng** hộp `window.confirm()` / `confirm()`; dùng xác nhận ngay trong giao diện (inline hoặc modal).
