# 10. MVP Scope

[Impact–Effort Matrix](09-Impact-Effort-Matrix) · [MVP Scope](10-MVP-Scope) · [User Stories](11-User-Stories) · [Critical User Flows](12-Critical-User-Flows) · [Project Plan](13-Project-Plan)

> **Cập nhật ở Assignment 2:** Xem bảng đối chiếu chi tiết `F1–F6` ↔ màn hình Figma và giải trình thay đổi phạm vi tại [Assignment 2 — Product Design, Prototyping & Validation](Assignment-2-Product-Design-Prototyping-and-Validation).

### 10.1. Mục tiêu và phạm vi

MVP phục vụ **CLB CSE HitDad khoảng 30 thành viên** theo tài liệu TV1, với hai vai trò: người tổ chức có quyền admin và thành viên. Hành trình giá trị là **biết lịch → phản hồi → xác nhận có mặt → chia đội → chia tiền → theo dõi xác nhận thanh toán**. Messenger/Zalo tiếp tục phục vụ trò chuyện.

| Phạm vi | Chức năng và ranh giới |
|---|---|
| F1 — Lịch và phản hồi | Admin tạo/sửa lịch, hạn vote, chốt hoặc hủy; thành viên chọn JOIN (tham gia) hoặc LEAVE (không tham gia) và xem danh sách dự kiến. Thành viên không có quyền tạo lịch. |
| F2 — Thông báo | Báo trận mới, nhắc người chưa vote, mở đúng trận; vẫn xem lịch được khi từ chối quyền thông báo. |
| F3 — Điểm danh | Thành viên báo có mặt; admin rà soát danh sách chính thức, phân biệt vote, vắng, đến muộn và khách. |
| F4 — Chia đội | Chia đội từ danh sách có mặt đã xác nhận, dùng Tier S/A/B/C/D và bố trí thủ môn; admin chỉnh đội khi cần. Tiêu chí Tier công khai; thành viên xem Tier của mình. Quyền xem Tier người khác cần review và chốt theo [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier); admin xem theo quyền. Thông tin Tier và quyền được chuẩn bị độc lập với thao tác tại sân. |
| F5 — Chia tiền và QR | Admin xác nhận danh sách chịu tiền dựa trên người thực tế tham gia và tổng chi phí; hiển thị cách tính, số tiền mỗi người phải trả và VietQR đúng người nhận, số tiền. Tổng các khoản phải khớp tổng chi phí. |
| F6 — Trạng thái tiền | Tách chờ chuyển, đã báo chuyển và đã xác nhận. Admin đối chiếu và xác nhận thủ công, kể cả khi thành viên chưa báo đã chuyển; mở/quét QR không chứng minh đã nhận tiền. |

**Ngoài MVP:** chat nội bộ, ghép đối giao hữu, giải đấu/bảng xếp hạng, thanh toán trực tiếp chủ sân, widget và waitlist tự động. Khách trong danh sách điểm danh không đồng nghĩa mở thêm luồng waitlist.

**Phạm vi có điều kiện:** webhook là phần nâng cao của F6, chỉ triển khai khi T-03 đạt tiêu chí khả thi; xác nhận thủ công vẫn là phương án hoàn tất luồng theo [§7.2/A5](07-Evidence-Evaluation-and-Decisions#a5--khả-năng-xác-nhận-thanh-toán-tự-động). Kết quả thử H-A1 tại T-01 là căn cứ đánh giá app/PWA theo định hướng tại [§7.2/A1](07-Evidence-Evaluation-and-Decisions#a1--mức-độ-chấp-nhận-của-thành-viên).

### 10.2. Nền tảng hiện hữu và rủi ro

Web MVP đã được quan sát ở mức UI: form tạo/sửa lịch, quản lý điểm danh, kết quả chia đội, nhập tổng tiền và nút xác nhận tiền. Đây là cơ sở tham chiếu, chưa xác nhận hoạt động ghi dữ liệu hoặc API. Tự check-in, chỉnh đội thủ công, push và webhook thuộc phạm vi thiết kế mobile, chưa được coi là đã triển khai. Web đang hiển thị Tier của nhiều thành viên; phương án hạn chế quyền xem còn cần review theo [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier), chưa phải quyết định đã chốt.

Ba rủi ro trọng yếu là **H-A1** (hành vi dùng công cụ riêng), **H-A2** (nguyên nhân thời gian chết) và **H-A5** (khả thi webhook). Khảo sát chưa xác thực các giả thuyết này. README ghi 5 session mở vote và 2 trận đã đá, nhưng tổng số trong các báo cáo còn khác nhau. Dữ liệu hồi cứu được tách khỏi kế hoạch thử nghiệm bổ sung do TV4 đề xuất; số thao tác cần phân biệt người dùng tự thực hiện với admin nhập hộ khi đánh giá adoption.

Attendance và chi phí là đầu vào có thể thay đổi. Sửa danh sách hoặc khoản tiền sau khi phát sinh thanh toán phải qua bước rà soát và đối chiếu, không tự thay khoản đã thu. Tiêu chí thành công về adoption, thời gian và cân bằng đội được đánh giá bằng thử nghiệm, không suy ra từ việc hoàn tất chức năng.
