# Tên nội dung: Evidence Evaluation and Decisions

- **Người phụ trách:** Vũ Đức Thắng
- **Trạng thái:** Đang soạn
- **Issue liên quan:** [Gói A — Issue #1](https://github.com/HitDad/HitDad/issues/1)

## 7.1. Cơ sở đánh giá

Nhóm sử dụng:
- **Khảo sát 23 phản hồi:** 10 người chơi, 6 người vừa chơi vừa tổ chức
  và 7 người không chơi bóng, thu thập từ 07–17/10/2026.
- **Pilot web:** bản kiểm kê ghi nhận 4 trận, phân tích chi tiết
  trận 14/09/2026.

Khảo sát chủ yếu phản ánh lời kể, ý kiến và ý định. Nhóm không chơi bóng
chỉ dùng đánh giá concept. Pilot còn thiếu dữ liệu tự thao tác, số lần nhắc,
mốc thời gian và nguồn xác nhận thanh toán.

Có 9/16 người chơi/người tổ chức chọn quá 3 tính năng,
nên lượt chọn chỉ mang tính mô tả, không phải thứ hạng ưu tiên chắc chắn.

## 7.2. Quyết định đối với ba giả định ưu tiên

### A1 — Mức độ chấp nhận của thành viên

**Bằng chứng:** 9/10 người chơi đang dùng Messenger/Zalo;
8/10 dự định dùng lịch/vote với hầu hết hoặc mọi trận.
Pilot có dữ liệu đăng ký và tham gia, nhưng chưa xác định đầy đủ
tự thao tác, nhập hộ và số lần nhắc.

**Quyết định: Investigate further — Nghiên cứu thêm.**

Ý định tích cực chưa xác nhận hành vi hoặc mức sẵn sàng cài app.
Phản hồi của người không chơi bóng không được dùng để kết luận
mức chấp nhận của thành viên CLB.

**Hệ quả:** tiếp tục kiểm tra hành vi qua nhiều session,
phân biệt dùng link với cài app. Giữ web/PWA là phương án dự phòng;
ưu tiên giảm thao tác và công sức chuyển đổi.

### A2 — Nguyên nhân thời gian chờ tại sân

**Bằng chứng:** 6/10 người chơi chọn “đã vote nhưng không đến”
là khó khăn lớn nhất khi chốt danh sách. Pilot ghi nhận điểm đội gần nhau
nhưng chưa có mốc thời gian để xác định nguyên nhân chờ.

**Quyết định: Investigate further — Nghiên cứu thêm.**

Chưa xác nhận thời gian chờ 15–20 phút hoặc chia đội là nguyên nhân chính.
Điểm Tier cân bằng không chứng minh tiết kiệm thời gian.

**Hệ quả:** không trình bày “bóng lăn sau 3 phút” như kết quả đã đạt.
Bổ sung quan sát thời gian; dùng danh sách có mặt để chốt đội hình,
cho phép điều chỉnh khi quân số thay đổi.

### A5 — Khả năng xác nhận thanh toán tự động

**Bằng chứng:** 13/16 đánh giá VietQR tiện lợi;
6/6 người tổ chức thấy theo dõi thanh toán hữu ích.
Pilot ghi nhận khoản qua VietQR và tiền mặt, nhưng chưa có log
chứng minh nguồn cập nhật tự động.

**Quyết định về giả định: Investigate further — Nghiên cứu thêm.**
**Quyết định về giải pháp: Revise — Điều chỉnh.**

Nhu cầu thanh toán không chứng minh khả năng tích hợp webhook.

**Hệ quả:** MVP ưu tiên tính rõ khoản đóng và theo dõi trạng thái,
với luồng xác nhận thủ công. Tự động cập nhật chỉ được bổ sung khi
đã kiểm tra điều kiện dịch vụ, tài khoản và giao dịch thực tế.
Giá trị cốt lõi không phụ thuộc hoàn toàn vào webhook.

## 7.3. Các giả định có bằng chứng bổ sung

| Giả định | Bằng chứng | Quyết định và hệ quả |
|---|---|---|
| **A3 — Khó chốt quân số** | 6/6 người tổ chức ghi nhận thông tin trôi; 5/6 gặp khó khi ước tính quân số; 8/10 người chơi từng lỡ/quên phản hồi | **Keep:** tiếp tục giải quyết việc theo dõi lịch, phản hồi và đối chiếu người có mặt. Chưa khẳng định tính năng đề xuất đã giải quyết hiệu quả. |
| **A4 — Bất tiện sau trận** | 5/6 người tổ chức ghi nhận bất tiện do lệch danh sách; 4/6 tự báo công việc sau trận mất trên 10 phút; 6/6 đánh giá theo dõi thanh toán hữu ích | **Keep:** giữ hướng minh bạch chi phí và theo dõi thanh toán. Chưa khẳng định giảm số lần nhắc hoặc thu tiền nhanh hơn. |

Các quyết định Keep chỉ đủ để tiếp tục nghiên cứu và thiết kế,
không xác nhận nhu cầu của toàn bộ thị trường.

## 7.4. Điều chỉnh tính năng chia đội theo Tier

6/10 người chơi và 3/6 người tổ chức đồng ý Tier có thể hỗ trợ chia đội
cân bằng hơn. Tuy nhiên, phản hồi cũng nêu lo ngại thiếu minh bạch,
thiên vị và ảnh hưởng quan hệ giữa thành viên.

**Quyết định: Revise — Điều chỉnh phương án chia đội.**

- Giải thích tiêu chí Tier và cách phân bổ đội.
- Cho phép chủ kèo điều chỉnh: được 6/10 người chơi và 4/6 người tổ chức đồng ý.
- Cân nhắc quyền xem Tier sau khi tìm hiểu thêm về riêng tư và sự chấp nhận;
  chưa mặc định chỉ được xem Tier của bản thân.
- Kiểm tra cảm nhận công bằng sau trận và đối chiếu đội hình pilot.
- Không dùng tuyên bố “loại bỏ hoàn toàn tranh cãi”.

Việc giữ tính năng và mức tự động hóa trong MVP sẽ được cân nhắc
cùng Impact–Effort Matrix, không chỉ dựa trên tính khác biệt.

## 7.5. Tổng hợp thay đổi đối với dự án

| Nội dung | Hướng xử lý |
|---|---|
| Lịch, phản hồi và thông báo | Ưu tiên đánh giá trong luồng cốt lõi; kiểm tra hiệu quả thực tế |
| Điểm danh và quân số | Phân biệt đăng ký với có mặt; làm rõ vai trò cập nhật và khách |
| Chia đội | Minh bạch, có thể điều chỉnh; chưa hứa tiết kiệm thời gian hay hết tranh cãi |
| Thanh toán | Minh bạch khoản đóng, xác nhận thủ công; webhook là phương án có điều kiện |
| Nền tảng | Tiếp tục hướng mobile, giữ web/PWA để xử lý rào cản cài đặt |

A1, A2 và A5 vẫn còn thiếu bằng chứng trực tiếp. Nhóm tiếp tục thiết kế
ở mức phù hợp với điều đã biết, đồng thời ưu tiên kiểm chứng các rủi ro này
trước khi đầu tư sâu vào phần phụ thuộc.

Các quyết định được cập nhật khi có dữ liệu mới và liên kết tới
Business Canvas, MVP Scope, User Stories, User Flows và Project Plan.
