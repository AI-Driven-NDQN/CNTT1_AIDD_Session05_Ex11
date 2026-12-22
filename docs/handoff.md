# Bản bàn giao (Handoff)

## Trạng thái hiện tại
- **Đổi giờ lịch đặt phòng** (cập nhật từ ghi chép #8): Ghi chép cũ nói *"đã làm giao diện, chưa lưu"*, nhưng đối chiếu code `starter-booking-app`:
  - Backend `server/index.js` đã có API `PATCH /api/bookings/:id/reschedule` (có kiểm tra trùng giờ trả `409`, hủy dòng cũ bằng `cancelled_at` và chèn dòng mới trong transaction).
  - Frontend `src/MyBookings.jsx` đã gọi `PATCH /api/bookings/:id/reschedule` khi bấm `Lưu giờ`.

## Bước tiếp theo
- Kiểm thử thao tác **đổi giờ sang khung giờ bị trùng** (xác nhận API trả `409` và giao diện hiển thị đúng thông báo lỗi, không làm mất lịch cũ).
