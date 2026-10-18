# Tên nội dung: Critical Assumptions

- **Người phụ trách:** Vũ Đức Thắng
- **Trạng thái:** Bản nháp — chờ review
- **Issue liên quan:** [Gói A — Issue #1](https://github.com/HitDad/HitDad/issues/1)

## 3.1. Danh sách giả định

Nhóm đánh giá các giả định theo **tầm quan trọng nếu sai** và **độ chắc chắn
hiện tại**. Giả định quan trọng nhưng ít bằng chứng được ưu tiên nghiên cứu.

Các mức đánh giá dưới đây là nhận định ban đầu của nhóm, chưa phải kết luận
nghiên cứu. Trải nghiệm nội bộ cần được đối chiếu bằng nguồn cụ thể.

| ID | Giả định | Hệ quả nếu sai | Tầm quan trọng | Độ chắc chắn ban đầu |
|---|---|---|---|---|
| A1 | Thành viên chấp nhận dùng công cụ ngoài Messenger để phản hồi tham gia và thực hiện các tác vụ thuộc vai trò của mình, không cần nhắc nhiều lần. | Chủ kèo vẫn phải nhập hộ và nhắc thủ công; nhóm cần giảm thao tác, đổi cách tiếp cận hoặc xem lại hướng app riêng. | Rất cao | Thấp |
| A2 | Thời gian chờ tại sân đáng kể, ước tính 15–20 phút, và nguyên nhân chính là chia đội/phân công thủ môn thay vì chờ người đến muộn. | Chia đội nhanh không tiết kiệm được nhiều thời gian; cần điều chỉnh giá trị đề xuất và mức ưu tiên tính năng. | Cao | Trung bình |
| A3 | Bình chọn trên Messenger thường khó chốt chính xác do phản hồi chưa rõ, thiếu phản hồi hoặc thay đổi sát giờ. | Chức năng vote riêng tạo ít khác biệt; cần xem lại giá trị ngoài vai trò cung cấp dữ liệu cho các bước sau. | Trung bình | Trung bình–Cao |
| A4 | Theo dõi và thu tiền sau trận gây phiền toái đáng kể cho chủ kèo do trả chậm, quên trả hoặc phải nhắc nhiều lần. | Chức năng chia tiền và theo dõi công nợ có thể tạo ít giá trị hơn dự kiến. | Trung bình | Trung bình–Cao |
| A5 | Có thể tích hợp xác nhận thanh toán tự động cho tài khoản cá nhân của chủ kèo qua dịch vụ phù hợp, chẳng hạn webhook của PayOS. | Phải dùng quy trình xác nhận thủ công và bỏ lời hứa tự động cập nhật công nợ khỏi phạm vi tương ứng. | Trung bình | Thấp |

## 3.2. Giả định ưu tiên nhất: A1 — Mức độ chấp nhận của thành viên

A1 được nghiên cứu trước vì dữ liệu tham gia và thanh toán ảnh hưởng trực tiếp
đến các bước tổ chức trận đấu. Nếu chủ kèo vẫn phải nhập hộ và nhắc thường xuyên,
lợi ích giảm công việc điều phối sẽ bị hạn chế.

- **Cụ thể:** xem xét hành vi của thành viên trên công cụ ngoài Messenger,
  với mục tiêu ban đầu không quá một lần nhắc cho mỗi tác vụ đến hạn.
  Chỉ tính tác vụ thuộc vai trò của thành viên; không mặc định họ phải tự
  điểm danh nếu quy trình giao việc đó cho admin.
- **Có thể kiểm chứng:** đo tỷ lệ tự thao tác, số lần nhắc và thời gian phản hồi;
  phân biệt thành viên tự làm với admin nhập hộ. Ngưỡng đánh giá và mẫu số
  sẽ được xác định trong Evidence Plan trước nghiên cứu bổ sung.
- **Quan trọng:** thiếu dữ liệu hoặc thao tác nhập hộ có thể làm giảm giá trị
  của toàn bộ quy trình.
- **Có thể đổi quyết định:** nếu thành viên chấp nhận mở link nhưng không muốn
  cài app, cân nhắc web/PWA hoặc cách truy cập từ Messenger. Nếu công cụ riêng
  không tạo đủ lợi ích, xem lại phạm vi và hướng sản phẩm.
- **Không chọn vì dễ xác nhận:** Messenger đã là kênh quen thuộc, trong khi
  lợi ích và công sức chuyển đổi của thành viên cần được tìm hiểu thực tế.

**Lưu ý:** hành vi trên web pilot chỉ hỗ trợ đánh giá việc dùng công cụ riêng,
chưa xác nhận mức sẵn sàng cài và duy trì sử dụng app mobile.

## 3.3. Giả định bổ sung: A2 — Nguyên nhân thời gian chờ tại sân

A2 kiểm tra cơ sở của giá trị tiết kiệm thời gian và tính năng hỗ trợ chia đội.

- **Cụ thể:** đo thời gian từ lúc bắt đầu giờ thuê sân tới lúc bóng lăn,
  tách các giai đoạn chờ người, khởi động, chia đội và phân công thủ môn.
- **Có thể kiểm chứng:** quan sát và ghi mốc thời gian tại các buổi thi đấu;
  ghi rõ những hoạt động diễn ra đồng thời để tránh cộng trùng.
- **Quan trọng:** nếu chia đội không phải nguyên nhân chính, việc tối ưu
  thuật toán chưa chắc giúp trận đấu bắt đầu sớm hơn.
- **Có thể đổi quyết định:** nếu chủ yếu chờ người đến muộn, cân nhắc ưu tiên
  phối hợp giờ đến hoặc chuẩn bị đội hình trước. Nếu thời gian chờ không
  đáng kể, giảm ưu tiên giá trị tiết kiệm thời gian, đồng thời đánh giá
  riêng lợi ích về cảm nhận công bằng.
- **Không chọn vì dễ xác nhận:** các hoạt động tại sân thường đan xen,
  nên cần quan sát thay vì chỉ hỏi cảm nhận.

Con số **15–20 phút** hiện là ước tính; **“bóng lăn sau 3 phút”** là mục tiêu
ban đầu, chưa phải kết quả đã đo hoặc lời hứa được xác nhận.

## 3.4. Giả định bổ sung: A5 — Khả năng xác nhận thanh toán tự động

A5 kiểm tra tính khả thi của phương án tự động cập nhật công nợ cho tài khoản
cá nhân của chủ kèo.

- **Cụ thể:** kiểm tra dịch vụ có thể cung cấp xác nhận giao dịch phù hợp
  để đối chiếu khoản phải đóng hay không; tạo VietQR riêng chưa đủ xác nhận tiền.
- **Có thể kiểm chứng:** đối chiếu điều kiện đăng ký, tài khoản được hỗ trợ
  và tài liệu tích hợp của PayOS hoặc dịch vụ tương tự; kiểm tra cấu hình,
  log và kết quả thử nghiệm đã có. Nếu còn thiếu, thực hiện thử nghiệm
  có kiểm soát để kiểm tra giao dịch và cập nhật trạng thái.
- **Quan trọng:** kết quả quyết định mức tự động hóa, luồng thanh toán
  và công việc tích hợp cần thiết.
- **Có thể đổi quyết định:** nếu không khả thi, dùng VietQR/thông tin
  chuyển khoản, cho thành viên báo đã chuyển và chủ kèo xác nhận;
  bỏ tuyên bố tự động cập nhật công nợ khỏi scope và Canvas tương ứng.
- **Không chọn vì dễ xác nhận:** điều kiện dịch vụ và khả năng tích hợp
  nằm ngoài quyền kiểm soát của nhóm; phát hiện muộn có thể buộc đổi luồng.

Việc xác nhận giao dịch tự động không tự chứng minh giảm trả chậm hoặc số lần
nhắc tiền; các lợi ích đó cần bằng chứng hành vi riêng.

## 3.5. Lý do chưa ưu tiên A3 và A4

Nhóm đã có trải nghiệm nội bộ liên quan đến khó chốt quân số và theo dõi
thanh toán, nên tạm đánh giá A3, A4 chắc chắn hơn A1. Tuy nhiên, trải nghiệm
của nhóm phát triển có thể thiên lệch và không thay thế nghiên cứu.

Dữ liệu về phản hồi chưa rõ, thay đổi sát giờ, khoản trả chậm và số lần nhắc
vẫn được ghi nhận song song. Nếu bằng chứng cho thấy các vấn đề này ít ảnh hưởng
hơn dự kiến, nhóm sẽ cập nhật mức ưu tiên, phạm vi và giá trị đề xuất.
