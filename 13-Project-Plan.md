# 13. Project Plan

[Impact–Effort Matrix](09-Impact-Effort-Matrix) · [MVP Scope](10-MVP-Scope) · [User Stories](11-User-Stories) · [Critical User Flows](12-Critical-User-Flows) · [Project Plan](13-Project-Plan)

### 13.1. Milestones và công việc

Lịch bàn giao ASS1 theo README/issue nhóm: hoàn thành gói D ngày **19/10/2026**, tích hợp và nộp ngày **20/10/2026**. M0–M4 dưới đây là kế hoạch phát triển tiếp theo, tách khỏi thời hạn nộp báo cáo. Mã T-01–T-12 liên kết với bảng truy vết; trạng thái Backlog biểu thị công việc trong kế hoạch.

**M0 — Kiểm chứng; M1 — Nền tảng và thiết lập dùng chung; M2 — Lịch và phản hồi; M3 — Điểm danh và chia đội; M4 — Chi phí và thanh toán.** Đây là các mốc bàn giao chức năng, không quy định giờ người dùng được thao tác. Tiêu chí Tier và phân quyền được chuẩn bị ở M1; M3 tối ưu các thao tác cần thực hiện tại sân. T-01–T-03 là nghiên cứu bổ sung sau pilot hiện hữu. Chuẩn bị nền tảng có thể song song nghiên cứu; lựa chọn nền tảng và thiết kế chia đội phải xét kết quả H-A1/H-A2. Vai trò trong bảng thể hiện năng lực cần cho từng công việc; khi đưa vào To Do, mỗi task có một owner cá nhân và lịch thực hiện.

| Task / milestone | Đầu ra và phụ thuộc | Vai trò triển khai | Trạng thái kế hoạch |
|---|---|---|---|
| T-01 / M0 Kiểm chứng | Thử hành vi dùng liên kết trong 4 trận mới (quy mô TV4 đề xuất), theo cách đánh giá tại [§4.3](04-Evidence-Plan#43-a1--mức-độ-chấp-nhận-của-thành-viên); ghi rõ tự thao tác và nhập hộ | Research/pilot | Backlog |
| T-02 / M0 | Đo riêng chờ người, chia đội, thủ môn theo [§4.4](04-Evidence-Plan#44-a2--nguyên-nhân-thời-gian-chờ-tại-sân); không lấy điểm đội thay thời gian | Research/pilot | Backlog |
| T-03 / M0 | Kiểm chứng khả thi VietQR/webhook theo H-A5 và [§4.5](04-Evidence-Plan#45-a5--khả-năng-xác-nhận-thanh-toán-tự-động); không coi tài liệu nhà cung cấp là kết quả thử | Kỹ thuật tích hợp | Backlog |
| T-04 / M1 Nền tảng | Xác thực, phân quyền, mô hình dữ liệu, rà soát API; lựa chọn app/PWA theo đánh giá T-01 | Backend/mobile | Backlog |
| T-09 / M1 Thiết lập dùng chung | Tiêu chí Tier, dữ liệu Tier và quyền xem theo vai trò sau review [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier); truy cập độc lập với buổi đá; sau T-04 | Backend/mobile | Backlog |
| T-05 / M2 Trước trận | Lịch, JOIN/LEAVE, danh sách, khóa/hủy/lưu lỗi; sau T-04 | Backend/mobile | Backlog |
| T-06 / M2 | Thông báo/nhắc đúng người và đúng trận; sau T-04/T-05 | Backend/mobile | Backlog |
| T-07 / M3 Điểm danh | Check-in và admin xác nhận, tách dữ liệu nhập hộ; sau T-04/T-05 | Backend/mobile | Backlog |
| T-08 / M3 | Chia đội theo Tier/thủ môn, chỉnh đội thủ công và kiểm tra trước công bố; sau T-07/T-09 và đánh giá T-02 | Thuật toán/backend/mobile | Backlog |
| T-10 / M4 Sau trận | Xác nhận danh sách chịu tiền, tính tiền/QR, kiểm tra làm tròn và khách; sau T-07 | Backend/mobile | Backlog |
| T-11 / M4 | Theo dõi và xác nhận thủ công, sửa nhầm; sau T-10 | Backend/mobile | Backlog |
| T-12 / M4 | Webhook, callback sai/trùng và fallback; chỉ sau T-03 đạt và T-11 | Kỹ thuật tích hợp | Backlog — có điều kiện |

### 13.2. Theo dõi và điều kiện hoàn tất

Quy trình công việc: **Backlog → To Do → In Progress → Review → Done**. Mỗi issue có owner, milestone, phụ thuộc, mã F/US/UF hoặc H-A, tiêu chí chấp nhận và liên kết đầu ra. Phụ thuộc trong bảng xác định thứ tự triển khai; T-12 chỉ được đưa vào thực hiện khi T-03 đạt tiêu chí và T-11 hoàn tất.

Review kiểm tra phân quyền và riêng tư Tier ở T-04/T-09; lịch, thông báo và lỗi lưu ở T-05/T-06; danh sách có mặt, bố trí thủ môn, chỉnh đội và kiểm tra trước công bố ở T-07/T-08; làm tròn, sửa khoản và phân biệt báo chuyển/xác nhận ở T-10/T-11; callback sai, trùng và fallback ở T-12. Task chỉ chuyển Done khi đạt tiêu chí chấp nhận và có bằng chứng review. Khi quyết định sản phẩm thay đổi, cập nhật đồng bộ **scope → stories → flows → tasks**, kèm lý do và bằng chứng liên quan.