# Tên nội dung: Mobile Product Rationale

- **Người phụ trách:** Phạm Xuân Vũ
- **Trạng thái:** Bản nháp — chờ review
- **Issue liên quan:** [Gói C — Issue #3](https://github.com/HitDad/HitDad/issues/3)

### 2.1. Phân tích tác vụ và bối cảnh sử dụng (Tasks & Context)

- **Bối cảnh di chuyển và tương tác tức thời:** Chủ kèo và thành viên CLB
  cần phản hồi tham gia, xem thông tin trận đấu và thanh toán trong các
  khoảng thời gian ngắn, trước trận, ngay tại sân hoặc sau trận.
  Điện thoại cá nhân phù hợp để thực hiện xuyên suốt những tác vụ này.

- **Các tương tác ngắn, lặp lại theo lịch thi đấu:**
  - **Vote/điểm danh:** hướng tới thao tác đơn giản để phản hồi tham gia
    hoặc ghi nhận người có mặt. Mục tiêu thao tác 3–5 giây cần được kiểm thử;
    vai trò thực hiện điểm danh sẽ được xác định trong user flows.
  - **Thanh toán VietQR/deeplink:** hỗ trợ truy cập thông tin chuyển khoản
    hoặc chuyển sang ứng dụng thanh toán tương thích, giảm nhập liệu.
    Mốc 5–10 giây là mục tiêu thiết kế ban đầu, chưa phải kết quả đo.
  - **Xem và điều chỉnh đội hình:** thực hiện ngay tại sân, khi người chơi
    đang tập hợp hoặc khởi động và cần truy cập thông tin nhanh.

### 2.2. Khả năng di động phù hợp với HitDad (Mobile Capabilities)

| Đặc điểm | Ứng dụng đề xuất trong HitDad |
|---|---|
| **Push notification** | Gửi lời nhắc vote hoặc thanh toán gắn với từng session, giúp người dùng truy cập trực tiếp tác vụ thay vì tìm lại thông tin giữa các đoạn chat. Hiệu quả phụ thuộc quyền thông báo và thiết lập thiết bị; cần tránh gửi quá nhiều. |
| **Deeplink và VietQR** | Hỗ trợ mở ứng dụng thanh toán tương thích hoặc cung cấp thông tin chuyển khoản, giảm việc nhập lại số tài khoản, số tiền và nội dung. Khả năng hỗ trợ cần kiểm tra theo từng ứng dụng; chưa khẳng định hoàn tất trong 1–2 thao tác. |
| **Lưu dữ liệu cục bộ** | Cho phép xem lại danh sách hoặc đội hình đã tải khi mạng tại sân yếu. Dữ liệu cần hiển thị thời điểm cập nhật và trạng thái đồng bộ. |
| **Thiết bị cá nhân** | Tập trung thông tin tham gia, đội hình và khoản cần đóng của từng người trong một điểm truy cập thường xuyên. |

Các khả năng trên là hướng đề xuất, chưa mặc định đã được triển khai hoặc
đều thuộc MVP. Việc tạo VietQR không tự đồng nghĩa với xác nhận đã nhận tiền.

### 2.3. Hạn chế của mobile và hướng xử lý trong thiết kế

- **Kết nối mạng chập chờn tại sân:** cân nhắc tải trước danh sách và đội hình
  vào bộ nhớ cục bộ. Người dùng có thể xem bản đã lưu; thao tác cập nhật
  cần báo rõ đang chờ đồng bộ hoặc thất bại.

- **Màn hình nhỏ và thao tác trong thời gian ngắn:** ưu tiên nút dễ chạm,
  ít nhập liệu, danh sách đội hình/Tier rõ ràng và thông tin thiết yếu.
  Những thao tác có thể đơn giản hóa sẽ được thiết kế theo hướng một chạm.

- **Ma sát cài đặt và quyền thông báo:** thành viên phải cài thêm ứng dụng
  và có thể từ chối thông báo. Nhóm cần làm rõ lợi ích sử dụng, đồng thời
  bảo đảm người dùng vẫn tìm được thông tin quan trọng khi mở app.

- **Thanh toán trên cùng điện thoại:** không mặc định người dùng có thể
  dùng camera quét mã đang hiển thị trên chính thiết bị đó. Cần cân nhắc
  deeplink tương thích, lưu mã hoặc sao chép thông tin chuyển khoản.

### 2.4. Đánh giá các nền tảng thay thế (Web / Chatbot)

- **Web responsive/PWA:** mở ngay từ link trong nhóm chat, không nhất thiết
  phải gõ URL hoặc cài ứng dụng từ cửa hàng. Web trên điện thoại cũng đáp ứng
  được nhiều tác vụ cốt lõi và có thể hỗ trợ thông báo tùy nền tảng.
  Vì vậy, nhóm cần so sánh app với web mobile thực tế, thay vì chỉ so với PC.

  Nhóm ưu tiên app để xây dựng trải nghiệm sử dụng lặp lại trên thiết bị
  cá nhân, tổ chức các tác vụ theo session và chủ động thiết kế luồng
  thông báo, xem đội hình và hỗ trợ thanh toán. Lợi ích này cần đủ rõ
  để bù lại bước cài đặt và công sức bảo trì.

- **Chatbot trên Zalo/Messenger:** tận dụng kênh quen thuộc và phù hợp với
  lời nhắc hoặc phản hồi đơn giản. Tuy nhiên, việc tổ chức danh sách,
  điều chỉnh đội hình/Tier và đối soát nhiều trạng thái có thể cần giao diện
  chuyên biệt. Khả năng tích hợp còn phụ thuộc API và chính sách nền tảng;
  cần kiểm tra trước khi kết luận về giới hạn cụ thể.

### 2.5. Kết luận

Nhóm lựa chọn ứng dụng di động vì quy trình của HitDad diễn ra trước,
tại sân và sau trận, với các tác vụ ngắn, lặp lại trên điện thoại cá nhân.
App được định hướng làm điểm truy cập tập trung cho thông tin trận đấu,
đội hình và thanh toán; push notification và tích hợp thanh toán là những
khả năng có thể giảm công sức thao tác.

Web responsive/PWA vẫn là phương án thay thế phù hợp. Nhóm chấp nhận
đánh đổi về cài đặt, quyền thông báo và nguồn lực phát triển để theo đuổi
trải nghiệm app, đồng thời sẽ kiểm chứng lợi ích thực tế và mức sẵn sàng
sử dụng của thành viên. Kết quả web pilot chưa được xem là bằng chứng
người dùng sẵn sàng cài app.
