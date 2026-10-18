# Tên nội dung: Project Direction

- **Người phụ trách:** Vũ Đức Thắng
- **Trạng thái:** Bản nháp — chờ review
- **Issue:** [Gói A — #1](https://github.com/HitDad/HitDad/issues/1)

## 1.1. Tóm tắt dự án

CSE HitDad là ứng dụng di động được đề xuất nhằm hỗ trợ chủ kèo và thành viên
câu lạc bộ bóng đá nội bộ trong quy trình: chốt quân số → điểm danh →
chia đội → theo dõi chi phí và thanh toán.

Ứng dụng hướng tới giảm công việc điều phối thủ công, đồng thời giữ Messenger
làm kênh trò chuyện. Phạm vi MVP sẽ được chốt sau khi đánh giá bằng chứng.

## 1.2. Vấn đề và bối cảnh

Theo mô tả và quan sát ban đầu của nhóm, khó khăn xuất hiện ở ba thời điểm:

- **Trước trận:** phản hồi tham gia nằm rải rác trong Messenger, có người
  chưa trả lời hoặc trả lời chưa rõ, khiến chủ kèo phải tổng hợp và nhắc lại.
- **Tại sân:** việc tập hợp, chia đội và thống nhất người làm thủ môn có thể
  kéo dài thời gian chờ trong khi sân được thuê theo giờ.
- **Sau trận:** chủ kèo phải đối chiếu chuyển khoản với danh sách tham gia
  và nhắc các khoản chưa thanh toán.

Vấn đề cốt lõi là thông tin tham gia, hiện diện và thanh toán chưa được
quản lý nhất quán, khiến việc điều phối phụ thuộc nhiều vào theo dõi thủ công.

Mức độ thường xuyên và ảnh hưởng thực tế của các khó khăn này cần được
đối chiếu trong nghiên cứu.

## 1.3. Người dùng mục tiêu

Phạm vi nghiên cứu ban đầu là **CLB bóng đá CSE HitDad**, có khoảng
**30 thành viên** và lịch thi đấu hằng tuần theo thông tin nhóm cung cấp.

| Vai trò | Nhu cầu cần tìm hiểu |
|---|---|
| Chủ kèo | Chốt danh sách, tổ chức đội hình, tổng hợp chi phí và đối soát thanh toán |
| Thành viên | Phản hồi tham gia, nắm thông tin trận đấu và biết khoản cần đóng |

Nhóm giả định chủ kèo có động lực sử dụng cao hơn do trực tiếp điều phối.
Mức độ sẵn sàng sử dụng của cả hai vai trò chưa được xác nhận.

## 1.4. Cách giải quyết hiện tại

Hiện tại nhóm chủ yếu sử dụng poll và tin nhắn Messenger để chốt người,
thỏa thuận/oản tù xì tại sân để chia đội, rồi đối chiếu chuyển khoản thủ công.

Các cách này quen thuộc và không yêu cầu thêm công cụ. Tuy nhiên cách làm hiện tại nảy sinh ra những nỗi đau cần được nghiên cứu để tìm cách  khắc phục. 

## 1.5. Hướng giải pháp đề xuất

Bốn nhóm chức năng ứng viên gồm:

1. **Session và phản hồi:** tạo trận đấu, ghi nhận Tham gia / Báo vắng,
   phân biệt người chưa phản hồi.
2. **Điểm danh:** ghi nhận người có mặt; vai trò thực hiện và cách điều chỉnh
   sẽ được làm rõ trong stories và flows.
3. **Hỗ trợ chia đội:** cân nhắc trình độ, vị trí thủ môn và cho phép điều chỉnh.
4. **Chi phí và thanh toán:** tính khoản cần đóng, hỗ trợ VietQR và theo dõi
   trạng thái; tạo mã QR không đồng nghĩa với xác nhận đã nhận tiền.

Đây là hướng đề xuất, chưa phải scope đã chốt. Nhóm sẽ điều chỉnh theo
bằng chứng, sự chấp nhận của người dùng và tính khả thi trong môn học.