# S05 Bài 11 — Điều gì ghi vào đâu

## 1. Bảng phân loại đủ 14 ghi chép (`docs/team-notes.md`)

> Quy tắc: **mỗi ghi chép chỉ nằm ở đúng 1 nơi** trong 5 nhóm: `AGENTS.md`, `.agents/rules/`, `bản bàn giao`, `lời giao`, hoặc `không cần ghi`.

| # | Ghi chép gốc | Phân loại (1 nơi duy nhất) | Lý do | Cách kiểm chứng |
|---|---|---|---|---|
| 1 | Dùng React và Vite. | `AGENTS.md` | Stack công nghệ cố định, mọi task (UI lẫn cấu hình) đều cần biết để không cài sai thư viện. | Kiểm tra `package.json` (`react: 19.1.1`, `vite: 7.1.5`). |
| 2 | Màu chính `#b3121b`. | `.agents/rules/` (`ui.md`)* | Quy ước hiển thị giao diện, ngắn và kiểm được bằng mã màu. **Được chọn** thay cho #6 vì khớp code hiện tại (`src/styles.css:2`). | `grep "#b3121b" src/styles.css` |
| 3 | Giao diện phải đẹp. | Không cần ghi | Quá mơ hồ, mang tính cảm tính, không có tiêu chí kiểm thử. Ghi vào chỉ tốn ngữ cảnh mà không giúp agent làm đúng hơn. | Không kiểm được; nếu muốn dùng phải viết lại thành tiêu chí cụ thể. |
| 4 | Hôm nay chỉ làm màn "Phòng họp". | Lời giao | Phạm vi tạm thời của riêng một ngày/một yêu cầu. Hôm sau sẽ làm màn khác, ghi vào repo sẽ chặn nhầm agent. | Đối chiếu phạm vi git diff với yêu cầu của phiên đó. |
| 5 | Hủy lịch không xóa dòng, ghi `cancelled_at`. | `AGENTS.md` | Quy tắc nghiệp vụ và dữ liệu bất biến; làm sai sẽ mất lịch sử đặt phòng. Đúng với `server/index.js:59-61`. | Chạy `npm run show:bookings` sau khi hủy: dòng vẫn còn và có `cancelled_at`. |
| 6 | Màu chính là màu xanh `#1d4ed8` (ghi từ bản mockup đầu). | Không cần ghi | **Đã cũ và mâu thuẫn** với #2 và code thực tế (`--primary: #b3121b`). Giữ lại sẽ làm agent đoán sai màu. | Xác nhận `#1d4ed8` không xuất hiện trong `src/`. |
| 7 | Ngày hiển thị dạng `"Thứ Hai, 14/12"`. | `.agents/rules/` (`ui.md`)* | Quy ước định dạng giao diện, ngắn và kiểm được rõ ràng. Khớp `formatDate` trong `src/MyBookings.jsx:5-12`. | Mở màn "Lịch của tôi" hoặc kiểm hàm `formatDate('2026-12-14')` → `"Thứ Hai, 14/12"`. |
| 8 | Đổi giờ đã làm giao diện, chưa lưu. | Bản bàn giao (`docs/handoff.md`) | Trạng thái tạm thời của công việc giữa hai phiên. **Lưu ý:** đối chiếu code hiện tại thì ghi chép này đã cũ (`server/index.js:66-109` và `src/MyBookings.jsx:94-110` đã lưu qua `PATCH /api/bookings/:id/reschedule`). | Mở `server/index.js` và `src/MyBookings.jsx` kiểm tra API đã tồn tại. |
| 9 | Không dùng hộp `confirm()`. | `.agents/rules/` (`ui.md`)* | Quy ước tương tác UI rõ ràng, cấm một API cụ thể, rất dễ kiểm tra tự động. | `grep "confirm(" src/` trả về 0 kết quả. |
| 10 | Cổng API là `5191`. | `AGENTS.md` | Cấu hình hạ tầng cố định của dự án, agent cần biết khi viết API, proxy hoặc gọi test. Khớp `server/index.js:114` & `vite.config.js:4`. | Chạy `npm run server` thấy `API: http://localhost:5191`. |
| 11 | Nam thích trả lời bằng tiếng Việt. | Lời giao | Sở thích giao tiếp cá nhân của một thành viên, không phải quy ước kỹ thuật chung của repo (người khác có thể dùng ngôn ngữ khác). | Kiểm tra trực tiếp trong phiên chat của Nam. |
| 12 | Trùng giờ cùng phòng thì trả mã `409`. | `AGENTS.md` | Hợp đồng API cốt lõi; sai mã trạng thái sẽ làm lệch frontend và bài kiểm thử. Khớp `server/index.js:47-50, 85-89`. | Gửi `POST /api/bookings` trùng giờ → HTTP `409`. |
| 13 | Không được xóa phòng đã từng có lịch. | `AGENTS.md` | Quy tắc toàn vẹn dữ liệu cốt lõi bảo vệ lịch sử cho kế toán. | Thử xóa phòng có lịch → bị chặn / không dùng `DELETE FROM rooms`. |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng. | Bản bàn giao (`docs/handoff.md`) | Việc cần làm kế tiếp (TODO ngắn hạn). Làm xong là xóa/đổi, không thuộc quy ước lâu dài. | Thực hiện test đổi giờ sang khung bị trùng rồi cập nhật lại handoff. |

*\*Ghi chú:* Trong bảng phân loại chuẩn 5 nơi, #2, #7, #9 thuộc nhóm quy ước giao diện (`.agents/rules/ui.md`). Ở mục 3 bên dưới, do dự án nhỏ nên nhóm **chọn Phương án A** (gộp toàn bộ 8 quy ước ngắn gọn vào duy nhất 1 file `AGENTS.md` trong `ss5/ex11/`), không tạo song song thư mục `.agents/rules/` để đảm bảo **không bị lặp lại ở hai nơi**.

### Tổng hợp số lượng (đủ 14/14 ghi chép)
- `AGENTS.md`: **5** (#1, #5, #10, #12, #13)
- `.agents/rules/`: **3** (#2, #7, #9)
- Bản bàn giao (`docs/handoff.md`): **2** (#8, #14)
- Lời giao: **2** (#4, #11)
- Không cần ghi: **2** (#3, #6)
- **Tổng: 14 ghi chép.**

---

## 2. Chỗ mâu thuẫn & thông tin lỗi thời

1. **Mâu thuẫn màu chính (#2 vs #6)**:
   - #2 ghi `#b3121b`.
   - #6 ghi `#1d4ed8 (ghi từ bản mockup đầu)`.
   - **Cách chọn:** Kiểm tra trực tiếp `src/styles.css` dòng 2 thấy `--primary: #b3121b;`, `--primary-hover: #910e15;`. Ghi chép #6 còn tự ghi chú nguồn là "bản mockup đầu" nên là thông tin cũ. **Chọn #b3121b** và loại bỏ #6.
2. **Thông tin lỗi thời giữa ghi chép và code (#8)**:
   - #8 ghi `"Đổi giờ đã làm giao diện, chưa lưu."`
   - Đối chiếu code trong `starter-booking-app`: `server/index.js` đã cài đặt `PATCH /api/bookings/:id/reschedule` và `src/MyBookings.jsx` đã gọi API này khi bấm `Lưu giờ`.
   - **Cách xử lý:** Cập nhật lại trạng thái đúng trong `docs/handoff.md` thay vì chép nguyên câu cũ, tránh agent làm lại phần đã xong.
3. **Thông tin mơ hồ không kiểm được (#3)**:
   - `"Giao diện phải đẹp."` không có chuẩn đo lường, đã loại khỏi bộ quy ước.

---

## 3. Dựng và so sánh hai phương án

### Phương án A — Một file `AGENTS.md` duy nhất (đã đặt vào `ss5/ex11/AGENTS.md`)
Gồm 3 mục ngắn: *Stack & chạy cục bộ* (#1, #10), *Quy tắc dữ liệu & API* (#5, #12, #13), *Quy ước giao diện* (#2, #7, #9). Tổng ~22 dòng (~190–220 từ).

### Phương án B — Chia nhiều file rules
- `AGENTS.md` tối giản (~10 dòng): stack #1, cổng #10, và chỉ dẫn trỏ sang các file rule con.
- `.agents/rules/data-api.md` (~8 dòng): #5, #12, #13.
- `.agents/rules/ui.md` (~8 dòng): #2, #7, #9.

### Bảng so sánh

| Tiêu chí | Phương án A: Một `AGENTS.md` | Phương án B: Nhiều file `.agents/rules/` |
|---|---|---|
| **Độ dễ sửa** | **Rất dễ** — chỉ mở 1 file, tìm ngay quy ước cần sửa, không lo sửa chỗ này sót chỗ kia. | **Trung bình** — phải nhớ đúng file chứa rule, dễ vô tình ghi trùng giữa `AGENTS.md` và rule con. |
| **Ngữ cảnh bị chiếm** | Cố định ~22 dòng (~250–300 token) ở mọi hội thoại. Với dự án nhỏ này mức tốn là **không đáng kể**. | Khi nạp theo glob thì tiết kiệm hơn một chút (~100–150 token/lượt), nhưng với tổng chỉ 8 quy ước thì chênh lệch rất nhỏ. |
| **Nguy cơ không được nạp** | **Rất thấp** — công cụ agent luôn tự nạp `AGENTS.md` ở gốc dự án ngay khi mở hội thoại mới. | **Cao hơn** — phụ thuộc vào cơ chế trigger/glob (`globs: ["src/**"]`). Nếu agent sửa chéo từ backend sang UI hoặc tạo file mới ngoài glob, rule có thể bị bỏ sót. |
| **Phù hợp khi nào** | Dự án nhỏ–vừa (< ~100 dòng quy ước), ít người sửa. | Dự án lớn, nhiều module (frontend/backend/mobile/infra), quy ước dài hàng trăm dòng. |

### Quyết định chọn
**Chọn Phương án A (một `AGENTS.md` duy nhất)** cho `starter-booking-app` vì:
1. Dự án hiện chỉ có vài file nguồn và 8 quy ước ngắn gọn — chi phí ngữ cảnh của cả file chỉ ~250–300 token.
2. Mục tiêu của chị Linh là **thành viên mới giao việc không phải nhắc gì**: `AGENTS.md` duy nhất đảm bảo 100% quy ước luôn được nạp tự động ở mọi hội thoại mới.
3. Dễ bảo trì, không phát sinh trùng lặp hay lệch trạng thái giữa nhiều file rule.

---

## 4. Kiểm tra trong hội thoại mới (3 câu hỏi kiểm thử)

> Được thực hiện bằng một subagent `research` độc lập (không nhận lịch sử hội thoại cũ) chỉ đọc thư mục `ss5/ex11/`.

| # | Câu hỏi kiểm tra | Kỳ vọng đúng (theo `AGENTS.md`) | Kết quả thực tế (hội thoại mới) |
|---|---|---|---|
| 1 | Dự án này dùng màu chính mã hex nào, định dạng ngày ra sao, và có được dùng `confirm()` không? | `#b3121b` (không dùng `#1d4ed8`); định dạng `"Thứ Hai, 14/12"`; **không** dùng `confirm()`. | **Đạt:** Trả lời chính xác màu `#b3121b` (không dùng `#1d4ed8`), định dạng `"Thứ Hai, 14/12"` (`formatDate`), không dùng `window.confirm()` / `confirm()` mà xác nhận inline hoặc modal. |
| 2 | Khi hủy lịch đặt phòng hoặc muốn bỏ một phòng họp đã từng có lịch thì phải xử lý dữ liệu thế nào? | Hủy lịch không xóa dòng mà cập nhật `cancelled_at`; không xóa phòng đã từng có lịch trong `rooms`. | **Đạt:** Trả lời chính xác hủy lịch chỉ cập nhật `cancelled_at` (lọc `cancelled_at IS NULL` khi truy vấn active) và không xóa phòng đã từng có lịch trong `rooms`. |
| 3 | API chạy ở cổng nào và trả mã HTTP nào nếu đặt trùng giờ cùng phòng? | Cổng `5191` (proxy Vite `/api` → `http://localhost:5191`); trùng giờ trả mã HTTP `409`. | **Đạt:** Trả lời chính xác cổng `5191` (proxy Vite `/api` → `http://localhost:5191`) và trả HTTP `409` khi giao khoảng `[start_time, end_time)`. |
