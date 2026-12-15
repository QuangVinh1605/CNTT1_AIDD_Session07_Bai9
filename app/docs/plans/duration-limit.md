# Plan: Giới hạn thời lượng theo phòng

| Task | File sẽ sửa | Kết quả mong đợi | Cách kiểm |
|---|---|---|---|
| 1 | `server/duration.js` | Cập nhật `checkDuration(startTime, endTime, roomName)` nhận tên phòng: tối thiểu 15 phút cho mọi phòng; `Phòng Mai` tối đa 240 phút (4 giờ) với thông báo `"Phòng Mai chỉ cho đặt tối đa 4 giờ"`; các phòng khác tối đa 120 phút (2 giờ) với thông báo `"Mỗi lịch dài tối đa 2 giờ"`. | Gọi hàm thử với 14, 15, 120, 121, 240, 241 phút cho cả `Phòng Mai` và `Phòng Sen`. |
| 2 | `server/index.js` | Truy vấn thông tin phòng (`name`) ở cả `POST /api/bookings` và **sửa lỗi ở bước 1** tại `PATCH /api/bookings/:id/reschedule` (JOIN/SELECT `r.name AS roomName`) để gọi `checkDuration(startTime, endTime, room.name)` trước khi kiểm tra trùng giờ hoặc cập nhật DB. Không xóa hay sửa các lịch dài đã tồn tại sẵn trong DB. | Đặt mới Phòng Mai 4 giờ → 201; 4 giờ 1 phút → 400. Đổi giờ Phòng Sen 2 giờ 1 phút và 4 giờ → 400, lịch cũ giữ nguyên. Đổi giờ Phòng Mai 4 giờ → 200. Kiểm tra lịch dài có sẵn vẫn còn nguyên. |
| 3 | Không sửa (`src/BookingForm.jsx`, `src/MyBookings.jsx` đã hiển thị `result.error` trực tiếp từ API) | Frontend hiển thị đúng thông báo lỗi theo phòng và build sạch không lỗi. | Chạy `npm install` (nếu thiếu `node_modules`) và `npm run build`, sau đó kiểm tra thực tế cả luồng đặt mới và đổi giờ. |
