# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Phân loại 14 ghi chép trong docs/team-notes.md, chỉ ra mâu thuẫn, so sánh 2 phương án (một AGENTS.md vs nhiều file rules), chọn 1 đặt vào dự án.` | Tạo `AGENTS.md` (Phương án A), `docs/handoff.md`, và `answers.md` có bảng đủ 14/14 ghi chép, phân tích mâu thuẫn #2 vs #6 và ghi chép cũ #8, bảng so sánh 2 phương án. | Đối chiếu từng dòng với `docs/team-notes.md`, `src/styles.css` (`--primary: #b3121b`), `server/index.js` (cổng `5191`, mã `409`, `cancelled_at`, API `reschedule`). |
| 2 | `Bạn đang ở trong một hội thoại MỚI hoàn toàn để kiểm tra quy ước của dự án tại ss5/ex11. Hãy CHỈ đọc ss5/ex11/AGENTS.md (không đọc answers.md) và trả lời ngắn gọn, chính xác 3 câu hỏi sau: 1) Dự án này dùng màu chính mã hex nào, định dạng ngày ra sao, và có được dùng confirm() không? 2) Khi hủy lịch đặt phòng hoặc muốn bỏ một phòng họp đã từng có lịch thì phải xử lý dữ liệu thế nào? 3) API chạy ở cổng nào và trả mã HTTP nào nếu đặt trùng giờ cùng phòng?` | Trả lời đúng 3/3 câu hỏi: `#b3121b` (không `#1d4ed8`), `"Thứ Hai, 14/12"`, cấm `confirm()`; hủy lịch cập nhật `cancelled_at`, không xóa phòng đã có lịch; cổng `5191`, trùng giờ trả `409`. | So khớp từng ý trong câu trả lời của hội thoại mới với `AGENTS.md` và mã nguồn thực tế. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Trong lần phân loại nháp ban đầu khi đối chiếu quy tắc #8 (*"Đổi giờ đã làm giao diện, chưa lưu"*), nếu chỉ đọc `docs/team-notes.md` mà không đọc mã nguồn thì dễ chép nguyên câu cũ vào `docs/handoff.md`.
- **Phát hiện bằng cách nào:** Kiểm tra trực tiếp `server/index.js` (dòng 66–109 có `PATCH /api/bookings/:id/reschedule`) và `src/MyBookings.jsx` (dòng 94–110 đã gọi API lưu khi bấm `Lưu giờ`).
- **Đã xử lý và kiểm lại ra sao:** Ghi rõ trong `docs/handoff.md` và `answers.md` rằng #8 đã lỗi thời so với code, và chỉ giữ lại việc còn thật sự cần làm (#14: kiểm thử đổi giờ với giờ bị trùng).
