# 16. Pilot Evidence

[Research](05-User-and-Market-Research) · [Evidence Register](14-Evidence-Register) · [Survey Anonymized Data](15-Survey-Anonymized-Data)

## Trạng thái nguồn

**Chưa có ảnh chụp, log hoặc bản xuất dữ liệu pilot gốc trong bộ bằng chứng bàn giao**, theo xác nhận của nhóm ngày **19/10/2026**. Vì vậy, phần dưới là **bản trích ẩn danh từ báo cáo Gói B do nhóm cung cấp**, mã `PILOT-SUM-01`. Không gọi đây là log hệ thống, quan sát trực tiếp của người đối chiếu hoặc bằng chứng ngân hàng.

Nguồn báo cáo: “Gói B — Kiểm kê dữ liệu pilot & Nghiên cứu người dùng / thị trường”, phần 1.1–1.3; người phụ trách gói B: Nguyễn Tăng Vũ, [issue #2](https://github.com/HitDad/HitDad/issues/2). Bản cũ có khảo sát n=12 và định nghĩa giả định khác; **không dùng phần khảo sát hoặc mã giả định cũ làm nguồn cho E1–E7**. Khảo sát hiện hành dùng [snapshot 23 phản hồi](15-Survey-Anonymized-Data).

Mã Mxx, A01 và G1–G4 dưới đây là bí danh đã có trong bản bàn giao; không công khai bảng nối với danh tính/tài khoản. Không liên kết bí danh này với R01–R23 của khảo sát.

## pilot-register

| Mã | Nội dung được báo cáo | Nguồn và mức xác minh | Cách sử dụng |
|---|---|---|---|
| PILOT-SUM-01 | Bản tổng hợp Gói B, một trận minh họa ngày 14/09/2026 | Báo cáo nhóm; chưa có dữ liệu gốc | Hiểu bối cảnh vận hành, nêu câu hỏi cần đối chiếu |
| PILOT-RAW-01 | Ảnh/log/bản xuất của từng session | **Chưa có** | Chưa thể kiểm chứng độc lập đăng ký, điểm danh, đội hình và khoản tiền |
| PILOT-TIME-01 | Mốc vote, số lần nhắc, giờ có mặt/chia đội/bóng lăn | **Chưa có** | Chưa xác nhận A1/A2 hoặc hiệu quả tiết kiệm thời gian |
| PILOT-PAY-01 | Nguồn cập nhật khoản tiền, timestamp, đối chiếu tiền nhận/webhook | **Chưa có** | Chưa xác nhận A5 hoặc tốc độ thu đủ tiền |

## reported-session

Trận minh họa được Gói B ghi ngày **14/09/2026, 18:30–20:30**. Ngày và số liệu dưới đây được giữ theo báo cáo, chưa xác minh từ hệ thống.

| Mục | Giá trị trong bản bàn giao | Giới hạn |
|---|---|---|
| Tài khoản | 30: 1 admin, 29 thành viên | Snapshot tài khoản chưa có ngày xuất; không phải mẫu số adoption |
| Tier | 27/29 thành viên có Tier | Chưa có lịch sử gán/sửa Tier |
| Đăng ký | 15 người | Chưa phân biệt tự thao tác/nhập hộ |
| Có mặt trong nhóm đăng ký | 14/15; M20 vắng chưa rõ lý do | Chưa có bản xuất attendance |
| Báo vắng | 4: M06, M08, M19, M23 | Không cộng vào người thực tế thi đấu |
| Khách | G1–G4; 4 người | Theo báo cáo, tổng người đá là 18 |
| Chi phí | 400.000 đồng / 18 ≈ 22.222 đồng/người | Đây là giá trị xấp xỉ; 18 × 22.222 = 399.996, còn 4 đồng cần quy tắc làm tròn |
| Thanh toán | Báo cáo ghi 15 khoản qua VietQR và 3 khoản tiền mặt | Chưa có nguồn xác nhận, timestamp hoặc giao dịch ngân hàng; chưa biết thủ công hay tự động |

## reported-teams

Quy đổi điểm trong báo cáo: S=5, A=4, B=3, C=2. D chưa xuất hiện trong đội hình minh họa.

| Đội | Đội hình trong bản bàn giao | Tổng điểm báo cáo |
|---|---|---|
| 1 | M24 (C, GK), M22 (S), G2 (S), G4 (A), M01 (B) | 19 |
| 2 | M02 (S, GK), G1 (S), M17 (A), M12 (B), M16 (C) | 19 |
| 3 | M24 (C, GK luân phiên), M15 (S), M07 (S), M10 (B), G3 (B) | 18 |

Danh sách có 15 vị trí nhưng chỉ **14 bí danh khác nhau**, do M24 xuất hiện hai đội; chưa đối chiếu được với tổng 18 người thi đấu. Chênh lệch điểm 1 không chứng minh công bằng thực tế hoặc trận bắt đầu nhanh hơn. Báo cáo nêu Tier hiển thị có khác danh sách gốc nhưng chưa có lịch sử để xác nhận nguyên nhân.

## Phạm vi pilot chưa thống nhất

Gói B cũ ghi 4 trận. Trang Research hiện ghi 5 trận; README/MVP Scope ghi 5 session mở vote và 2 trận đã diễn ra. Chưa có register từng session để xác nhận cùng hay khác mốc thống kê. Giữ đây là **điểm cần đối chiếu**, không chọn một tổng số để tính tỷ lệ. Kế hoạch thử nghiệm bốn trận mới ở Project Plan không phải dữ liệu đã thu.

## Liên hệ quyết định và công việc

| Câu hỏi | Kết luận hiện tại | Công việc và issue điều phối |
|---|---|---|
| A1: tự thao tác và duy trì dùng công cụ riêng? | Chưa xác nhận; tỷ lệ có mặt không phải tỷ lệ tự dùng app | T-01; [#2](https://github.com/HitDad/HitDad/issues/2) và [#1](https://github.com/HitDad/HitDad/issues/1) |
| A2: chia đội là nguyên nhân chính gây chờ? | Chưa có mốc đo; điểm Tier không trả lời câu hỏi thời gian | T-02; [#2](https://github.com/HitDad/HitDad/issues/2) và [#4](https://github.com/HitDad/HitDad/issues/4) |
| A5: tự động xác nhận thanh toán có khả thi? | Chưa có bằng chứng kỹ thuật/giao dịch | T-03, T-11/T-12 có điều kiện; [#1](https://github.com/HitDad/HitDad/issues/1) và [#4](https://github.com/HitDad/HitDad/issues/4) |

Issue trên là các issue gói công việc hiện hữu. T-xx là mã kế hoạch, chưa phải issue triển khai riêng. Bằng chứng pilot được bổ sung khi có nguồn gốc; không dùng dữ liệu giả để lấp mục còn thiếu.
