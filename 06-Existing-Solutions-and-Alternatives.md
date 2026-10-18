# Tên nội dung: Existing Solutions and Alternatives

- **Người phụ trách:** Phạm Xuân Vũ
- **Trạng thái:** Đang soạn
- **Issue liên quan:** [Gói C — Issue #3](https://github.com/HitDad/HitDad/issues/3)

## 6.1. Phạm vi so sánh

Nhóm so sánh quy trình hiện tại và các công cụ liên quan để xác định
nhu cầu đã được đáp ứng, khoảng trống và bài học cho HitDad.

Thông tin sản phẩm được tham khảo từ tài liệu nhà cung cấp;
đánh giá mức phù hợp với CLB là nhận định của nhóm, chưa phải kết quả
thử nghiệm trực tiếp từng sản phẩm.

## 6.2. Các giải pháp thay thế

### 1. Messenger/Zalo kết hợp theo dõi thủ công

- **Người dùng:** 9/10 người chơi trong khảo sát cho biết CLB đang dùng
  Messenger/Zalo; không khái quát tỷ lệ này cho toàn thị trường.
- **Điểm tốt:** kênh quen thuộc, thuận tiện trao đổi và chia sẻ thông tin.
- **Hạn chế ghi nhận:** 8/10 người chơi từng bỏ lỡ/quên phản hồi lịch;
  6/6 người tổ chức đồng ý thông tin có thể bị trôi.
- **Bài học:** giữ group chat để trò chuyện; tập trung thông tin trận,
  phản hồi và trạng thái thanh toán vào một nơi dễ theo dõi.

**Nguồn:** Khảo sát tại phần User / Market Research.

### 2. Google Sheets

- **Phù hợp:** chủ kèo cần danh sách, công thức chia tiền và bảng đối soát.
- **Điểm tốt:** linh hoạt cách tổ chức dữ liệu và tính toán.
- **Đánh đổi:** cần tự thiết kế bảng, quyền sửa và quy trình cập nhật.
  Sự thuận tiện trên điện thoại cần được thử với người dùng thực tế.
- **Bài học:** giữ tính minh bạch của bảng dữ liệu nhưng giảm thao tác nhập
  và tìm kiếm trong các tác vụ thường xuyên.

Không kết luận Sheets hoàn toàn thiếu thông báo:
Google có hỗ trợ thông báo có điều kiện với các điều kiện sử dụng nhất định.

**Nguồn:** [Google Sheets — Conditional notifications](https://support.google.com/docs/answer/14099459?hl=en).

### 3. BenchApp

- **Phù hợp:** người quản lý đội, người chơi và phụ huynh cần quản lý đội thể thao.
- **Điểm tốt:** theo nhà cung cấp, có lịch, phản hồi tham gia,
  quản lý thanh toán và chat nhóm.
- **Đánh đổi cần kiểm tra:** mức phù hợp với quy trình khách vãng lai,
  chia tiền từng trận và cách thanh toán của CLB tại Việt Nam.
  Chưa có cơ sở kết luận sản phẩm quá phức tạp hoặc thiếu mọi tích hợp nội địa.
- **Bài học:** lịch, phản hồi và thanh toán đã có giải pháp kết hợp;
  HitDad cần chứng minh lợi ích cụ thể trong bối cảnh CLB mục tiêu.

**Nguồn:** [BenchApp — Features](https://www.benchapp.com/features).

### 4. TeamSnap

- **Phù hợp:** đội thể thao cần quản lý lịch, khả năng tham gia và thu tiền.
- **Điểm tốt:** có quản lý availability/RSVP và công cụ thanh toán;
  phần thanh toán công bố sử dụng Stripe.
- **Đánh đổi cần kiểm tra:** điều kiện sử dụng thanh toán, chi phí
  và mức phù hợp với khoản chia tiền sân của chủ kèo.
- **Bài học:** cần liên kết danh sách tham gia với khoản phải đóng,
  đồng thời cho người dùng thấy rõ trạng thái và cách xác nhận.

**Nguồn:**
[TeamSnap — Team management](https://www.teamsnap.com/teams/fall),
[TeamSnap — Payments](https://www.teamsnap.com/teams/features/payments).

### 5. Gửi QR nhận tiền qua group chat

- **Phù hợp:** chủ kèo nhận tiền từ thành viên sau trận;
  ví dụ sử dụng mã QR nhận tiền của MoMo.
- **Điểm tốt:** tận dụng công cụ thanh toán người dùng đang có.
- **Hạn chế của quy trình thủ công:** nếu chỉ gửi QR, chủ kèo vẫn cần
  gắn giao dịch với người tham gia và khoản phải đóng của từng trận.
  Đây là hạn chế của cách tổ chức quy trình, không phải khẳng định
  mọi ứng dụng thanh toán đều thiếu công cụ theo dõi.
- **Bài học:** HitDad nên bổ sung ngữ cảnh trận đấu, khoản phải đóng
  và trạng thái xác nhận; khả năng tự động đối soát cần kiểm chứng qua A5.

**Nguồn:** [MoMo — QR nhận tiền](https://www.momo.vn/qr-da-nang).

## 6.3. Hệ quả cho HitDad

- Tập trung vào quy trình nội bộ CLB:
  **đăng ký → có mặt → chia đội → chi phí/thanh toán**.
- Giảm công sức chuyển đổi bằng cách giữ group chat làm kênh trao đổi.
- Ưu tiên thông tin rõ ràng, thao tác đơn giản và quyền điều chỉnh phù hợp.
- Không coi lịch, nhắc nhở hoặc thanh toán là tính năng độc quyền của HitDad.
- Xem Tier và tích hợp thanh toán nội địa là hướng khác biệt cần kiểm chứng,
  chưa khẳng định vượt trội.
- Chặn vote vì nợ là phương án cần nghiên cứu lợi ích và ma sát,
  chưa mặc định thuộc MVP.