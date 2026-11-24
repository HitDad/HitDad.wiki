# 12. Critical User Flows

[Impact–Effort Matrix](09-Impact-Effort-Matrix) · [MVP Scope](10-MVP-Scope) · [User Stories](11-User-Stories) · [Critical User Flows](12-Critical-User-Flows) · [Project Plan](13-Project-Plan)

> **Cập nhật ở Assignment 2:** Xem sơ đồ luồng tương tác chi tiết đồng bộ với Figma Prototype (gồm bản nháp chia đội, tự Check-in + Hoàn tác và khôi phục lỗi mạng) tại [Assignment 2 — Product Design, Prototyping & Validation](Assignment-2-Product-Design-Prototyping-and-Validation).

Ba luồng mô tả hành vi của mobile MVP theo phạm vi F1–F6 và quyết định tại [Mục 7 — Đánh giá bằng chứng và quyết định](07-Evidence-Evaluation-and-Decisions). Đăng nhập và kiểm tra quyền là tiền điều kiện; khi lưu thất bại, hệ thống giữ trạng thái trước đó, báo lỗi và cho thử lại.

### UF1 — Trước trận: lịch, thông báo và JOIN/LEAVE

```mermaid
flowchart TD
    A["Admin tạo lịch và hạn vote"] --> B["Thông báo; thành viên mở trận"]
    B --> C{"Trận còn mở và chưa hết hạn vote?"}
    C -->|Không| D["Xem trạng thái đóng vote, chốt hoặc hủy"]
    C -->|Có| E["Chọn JOIN hoặc LEAVE"]
    E --> F["Lưu phản hồi và danh sách dự kiến"]
    F --> G["Nhắc người chưa vote trước hạn"]
    G --> H{"Đủ người theo quy tắc?"}
    H -->|Có| I["Admin chốt; chuyển sang tại sân"]
    H -->|Không| J["Admin quyết định hủy hoặc điều chỉnh"]
```

Thành viên được đổi phản hồi khi trận còn mở và chưa hết hạn. Khi đổi giờ, admin thông báo và làm rõ yêu cầu vote lại. Nếu không nhận push, thành viên vẫn truy cập lịch qua app/liên kết.

### UF2 — Tại sân: xác nhận có mặt và chia đội

**Luồng hỗ trợ Tier:** ngoài thời điểm tại sân, thành viên mở mục Tier để xem Tier của mình và tiêu chí; admin truy cập thông tin Tier theo quyền. T-09/M1 chuẩn bị tiêu chí, dữ liệu và quyền truy cập để UF2 sử dụng; chính sách xem Tier được chốt qua review theo [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier). Việc xem Tier/tiêu chí không phải bước bắt buộc lặp lại khi điểm danh hoặc chia đội.

```mermaid
flowchart TD
    A["Thành viên báo có mặt; admin rà soát"] --> B{"Danh sách đủ và hợp lệ?"}
    B -->|Không| C["Bổ sung người hoặc khách; chờ đủ"]
    C --> A
    B -->|Có| D["Chia đội theo Tier và thủ môn"]
    D --> E{"Kết quả phù hợp?"}
    E -->|Không| F["Admin điều chỉnh đội thủ công"]
    F --> G["Kiểm tra lại rồi công bố đội hình"]
    E -->|Có| G
    G --> H["Có người đến muộn: admin rà soát lại"]
```

Tại sân tập trung vào điểm danh, xác nhận có mặt và chia đội; chỉnh đội thủ công là nhánh xử lý khi kết quả cần thay đổi. Chỉ chia đội từ danh sách có mặt đã được admin xác nhận. Khi thiếu thủ môn hoặc có người đến muộn, admin rà soát và điều chỉnh trước khi công bố lại. T-02 đánh giá riêng thời gian chờ và chia đội; cân tổng điểm không đủ để kết luận công bằng thực tế.

### UF3 — Sau trận: chia tiền, QR và theo dõi

```mermaid
flowchart TD
    A["Admin xác nhận người chịu tiền và tổng phí"] --> B{"Dữ liệu hợp lệ?"}
    B -->|Không| A
    B -->|Có| C["Hiển thị cách tính, tiền phải trả và QR"]
    C --> D["Thành viên chuyển qua ngân hàng"]
    D --> E{"Thành viên báo đã chuyển?"}
    E -->|Có| F["Ghi nhận đã báo chuyển"]
    E -->|Không| G["Admin đối chiếu giao dịch nhận tiền"]
    F --> G
    G --> H{"Khớp đúng người và số tiền?"}
    H -->|Chưa| I["Giữ chưa xác nhận; tiếp tục đối chiếu"]
    H -->|Có| J["Cập nhật đã xác nhận"]
```

Thành viên có thể báo đã chuyển; admin vẫn có thể đối chiếu và xác nhận khi chưa có báo chuyển. Nếu số tiền phải trả bị sai, thành viên phản hồi qua Messenger/Zalo; admin rà soát và công bố lại trước khi thanh toán. Nếu đã phát sinh chuyển khoản, admin đối chiếu khoản thực nhận trước khi điều chỉnh. Nếu T-03 đạt, webhook hợp lệ có thể cập nhật trạng thái thay bước thủ công; callback thiếu/sai/chưa rõ vẫn để chờ đối chiếu. Các khoản chưa xác nhận tiếp tục được theo dõi và đối chiếu thủ công.