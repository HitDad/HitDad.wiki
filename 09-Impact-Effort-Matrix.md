# 9. Impact–Effort Matrix

[Impact–Effort Matrix](09-Impact-Effort-Matrix) · [MVP Scope](10-MVP-Scope) · [User Stories](11-User-Stories) · [Critical User Flows](12-Critical-User-Flows) · [Project Plan](13-Project-Plan)

[Danh mục và định nghĩa E1–E7](14-Evidence-Register) · [Truy vết tới stories và issues](11-User-Stories)

### 9.1. Căn cứ và phương pháp ưu tiên

Phạm vi mobile dựa trên bằng chứng E1–E7 tại [Evidence Register](14-Evidence-Register) và các quyết định trong [Mục 7 — Đánh giá bằng chứng và quyết định](07-Evidence-Evaluation-and-Decisions). [Dữ liệu khảo sát ẩn danh](15-Survey-Anonymized-Data) được đối chiếu ngày 18/10/2026, gồm **23 phản hồi: 10 người chơi, 6 người tổ chức, 7 người không chơi bóng**. Trong mẫu, 8/10 người chơi từng bỏ lỡ lịch, 6/6 người tổ chức cần theo dõi tiền và 13/16 người thuộc nhóm mục tiêu thấy QR thuận tiện. E1/E2 hỗ trợ lịch và attendance; E4/E5 hỗ trợ chia tiền và theo dõi; E6 hỗ trợ QR; E7 hỗ trợ minh bạch Tier và chỉnh đội. Theo [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier), quyền xem Tier vẫn cần được nghiên cứu và chốt riêng; chưa mặc định thành viên chỉ xem Tier của mình.

Mẫu nhỏ, chủ yếu phản ánh lời kể và ý định, chưa chứng minh adoption hoặc hiệu quả thực tế. Câu Q13 có 9/16 phản hồi chọn quá giới hạn ba lựa chọn; số đếm 14/16 chọn thông báo chỉ được dùng như tín hiệu quan tâm, không phải thứ hạng top 3 hợp lệ. Bảy phản hồi không chơi bóng được dùng cho peer feedback, tách khỏi trải nghiệm nhóm mục tiêu.

Impact đo đóng góp cho hành trình và mức hỗ trợ của bằng chứng; effort gồm mobile, API, phân quyền và kiểm thử. Thang điểm 1–5, từ 4 là cao. Điểm là ước lượng tương đối phục vụ lập kế hoạch, không phải kết quả khảo sát.

### 9.2. Ma trận và quyết định

| Phạm vi | I | E | Ô ma trận | Quyết định và lý do |
|---|---:|---:|---|---|
| F1 — Lịch trận, JOIN/LEAVE, danh sách dự kiến | 5 | 3 | Impact cao / effort thấp | Giữ: đầu vào của toàn bộ hành trình, E1/E2. |
| F2 — Thông báo trận và nhắc chưa vote | 4 | 4 | Impact cao / effort cao | Giữ trong phạm vi TV4; tham chiếu [§7.5](07-Evidence-Evaluation-and-Decisions#75-tổng-hợp-thay-đổi-đối-với-dự-án); cần xử lý quyền thông báo và dừng nhắc đúng lúc. |
| F3 — Điểm danh và admin xác nhận người có mặt | 5 | 3 | Impact cao / effort thấp | Giữ: xử lý lệch vote/thực tế, E2/E4. |
| F4 — Tier, bố trí thủ môn, chỉnh đội và riêng tư | 3 | 5 | Impact thấp / effort cao | Giữ có giới hạn theo đánh giá TV4; tham chiếu [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier); giá trị thời gian/công bằng còn cần kiểm chứng. |
| F5 — Tính số tiền mỗi người cần trả và tạo VietQR | 5 | 3 | Impact cao / effort thấp | Giữ: minh bạch cách tính, giảm nhập lại thông tin chuyển khoản, E4–E6. |
| F6 — Trạng thái và xác nhận thủ công | 5 | 3 | Impact cao / effort thấp | Giữ: hoàn tất luồng tiền ngay cả khi H-A5 chưa được giải đáp. |
| F6 nâng cao — Xác nhận qua webhook đối soát | 3 | 5 | Impact thấp / effort cao | Có điều kiện: chỉ triển khai khi T-03 chứng minh khả thi theo H-A5. |
| Widget, waitlist tự động | 2 | 4 | Impact thấp / effort cao | Backlog; chưa đủ căn cứ để mở thêm luồng trong MVP. |
| Chat nội bộ | 1 | 5 | Impact thấp / effort cao | Loại: tiếp tục dùng Messenger/Zalo để trò chuyện. |

F4 được giữ với phạm vi giới hạn để thử điểm khác biệt, kèm chỉnh đội thủ công và đánh giá qua T-02. Tiêu chí Tier và phân quyền thuộc T-09/M1; điểm danh, chia đội và chỉnh đội theo từng trận thuộc T-07–T-08/M3. Tự động đối soát không phải điều kiện hoàn tất F5/F6. Đăng nhập, phân quyền và dữ liệu thuộc nền tảng T-04. Khi cần giảm công sức, ưu tiên hoãn webhook và các phần mở rộng, bảo toàn hành trình cốt lõi.
