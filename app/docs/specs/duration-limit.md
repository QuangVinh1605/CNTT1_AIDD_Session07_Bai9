# Spec: Giới hạn thời lượng một lịch

## Vấn đề
Có người giữ phòng cả ngày rồi chỉ dùng một tiếng. Tuy nhiên Phòng Mai thường dùng cho đào tạo nên cần thời lượng tối đa dài hơn hai phòng còn lại.

## Phạm vi
- Làm:
  - Mỗi lịch dài tối thiểu **15 phút** cho tất cả các phòng.
  - Thời lượng tối đa theo phòng: **Phòng Mai** tối đa **4 giờ** (240 phút); **Phòng Sen**, **Phòng Trúc** (và các phòng khác mặc định) tối đa **2 giờ** (120 phút).
  - Áp dụng thống nhất cho cả **đặt mới** và **đổi giờ**.
- Không làm:
  - Hạn mức tổng theo người đặt.
  - Tự động sửa hoặc hủy các lịch dài đã đặt trước đây.
  - Cho phép chuyển sang phòng khác trong thao tác đổi giờ.

## Trường hợp biên đã chốt (ngoài tin nhắn)
1. **Lịch dài đã đặt từ trước:** Các lịch có thời lượng vượt hạn mức đã tồn tại sẵn trong cơ sở dữ liệu được giữ nguyên ("không đụng vào"). Tuy nhiên, nếu người dùng thao tác **đổi giờ** trên chính lịch đó thì vẫn kiểm tra theo hạn mức mới của phòng: hợp lệ mới cho lưu, vượt giới hạn thì từ chối và giữ nguyên lịch cũ.
2. **Đổi giờ ở Phòng Mai so với hai phòng kia:** Thao tác đổi giờ kiểm tra theo đúng phòng của lịch đang sửa — Phòng Mai được đổi tối đa 4 giờ, Phòng Sen và Phòng Trúc tối đa 2 giờ.
3. **Giới hạn tối thiểu:** Phòng Mai vẫn áp dụng tối thiểu 15 phút như các phòng khác.
4. **Cách xác định phòng:** Dựa theo tên phòng (`Phòng Mai` tối đa 4 giờ; các phòng khác mặc định 2 giờ) để không phụ thuộc cứng vào ID phòng.

## Hành vi
- Lịch quá ngắn (< 15 phút) hoặc quá dài so với hạn mức của phòng (> 4 giờ với Phòng Mai, > 2 giờ với phòng khác) thì không lưu (và không hủy lịch cũ khi đổi giờ).
- Hiện lời báo lỗi tiếng Việt nói rõ giới hạn tương ứng:
  - Quá ngắn: `Mỗi lịch cần dài ít nhất 15 phút`
  - Quá dài ở Phòng Mai: `Phòng Mai chỉ cho đặt tối đa 4 giờ`
  - Quá dài ở phòng khác: `Mỗi lịch dài tối đa 2 giờ` (hoặc nêu rõ phòng đó chỉ cho đặt tối đa 2 giờ)

## Tiêu chí nghiệm thu
1. **Phòng Mai — đặt mới:** Đặt `08:00-12:00` (4 giờ) thành công; đặt `08:00-12:01` (4 giờ 1 phút) bị từ chối và báo rõ tối đa 4 giờ.
2. **Phòng Sen / Phòng Trúc — đặt mới:** Đặt `09:00-11:00` (2 giờ) thành công; đặt `09:00-11:01` (2 giờ 1 phút) bị từ chối và báo rõ tối đa 2 giờ.
3. **Giới hạn tối thiểu (mọi phòng):** Đặt `09:00-09:15` (15 phút) thành công; đặt `09:00-09:14` (14 phút) bị từ chối.
4. **Phòng Sen — đổi giờ (bao gồm sửa lỗi từ spec cũ):** Đổi giờ một lịch ở Phòng Sen thành thời lượng `2 giờ 1 phút` (ví dụ `09:00-11:01`) hoặc `4 giờ` (`08:00-12:00`) đều bị từ chối, lịch cũ giữ nguyên không bị hủy.
5. **Phòng Mai — đổi giờ:** Đổi giờ một lịch ở Phòng Mai thành thời lượng `4 giờ` (ví dụ `13:00-17:00`) thành công; đổi thành `4 giờ 1 phút` (`13:00-17:01`) bị từ chối, lịch cũ giữ nguyên.
6. **Lịch dài có sẵn từ trước:** Nếu cơ sở dữ liệu đã có một lịch dài > 2 giờ ở Phòng Sen, lịch đó vẫn hiển thị bình thường; chỉ khi đổi giờ sang thời lượng > 2 giờ mới bị từ chối và giữ nguyên lịch cũ.
