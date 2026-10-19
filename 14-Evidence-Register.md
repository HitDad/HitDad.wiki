# 14. Evidence Register and Traceability

[Research](05-User-and-Market-Research) · [Survey Anonymized Data](15-Survey-Anonymized-Data) · [Pilot Evidence](16-Pilot-Evidence) · [User Stories](11-User-Stories) · [Project Plan](13-Project-Plan)

## Quy ước

Danh mục được đối chiếu ngày **19/10/2026** trên snapshot **23 phản hồi**, gồm P=10 người chơi, O=6 người vừa chơi vừa tổ chức, C=7 người không chơi bóng. E1–E7 là **nhóm bằng chứng**; FINDxx là **phát hiện/diễn giải**. Hai bộ mã có quan hệ nhiều–nhiều, không đổi E1 thành FIND01 theo thứ tự. F1–F6 chỉ tính năng MVP, không phải findings. R01–R23 chỉ dòng khảo sát ẩn danh, khác R1–R9 là mã yêu cầu.

H-A1/H-A2/H-A5 trong gói MVP là cùng các giả định A1/A2/A5 tại [Critical Assumptions](03-Critical-Assumptions). Chúng chưa được khảo sát hoặc bản tổng hợp pilot xác nhận đầy đủ. Câu mở chỉ có chủ đề tổng hợp trong Research; bản trích công khai loại nội dung nguyên văn để tránh nhận diện người trả lời.

## Nguồn và trạng thái

| Source ID | Tài liệu công khai | Phạm vi sử dụng |
|---|---|---|
| SURVEY-23 | [Dữ liệu ẩn danh, từ điển câu hỏi và dòng](15-Survey-Anonymized-Data) | Câu trả lời đóng của snapshot 23 phản hồi; 16 thuộc nhóm mục tiêu, 7 concept tách riêng |
| QUESTIONNAIRE | [Nội dung bảng hỏi](https://docs.google.com/forms/d/156W0eNePpj9ySMyq7op0R5h41ZngfAHkuuAT4jatQaY/viewform) | Đọc cách đặt câu; bản hiện hành có thể thay đổi, từ điển tại SURVEY-23 ghi câu của snapshot |
| PILOT-SUM-01 | [Bản trích báo cáo pilot Gói B](16-Pilot-Evidence) | Báo cáo do nhóm cung cấp; chưa có ảnh/log/bản xuất gốc, không coi là dữ liệu độc lập đã xác minh |

## Evidence ID → nguồn → finding → story → feature → flow → issue

Các câu hỏi/mẫu dòng chi tiết và giới hạn nằm ở từng E bên dưới. T-xx dùng tên và ý nghĩa trong [Project Plan](13-Project-Plan).

Đích tra cứu: [FIND01–FIND09 tại Research](05-User-and-Market-Research#59-tổng-hợp-findings-theo-giả-định), [US1–US10 và nhu cầu/yêu cầu](11-User-Stories), [F1–F6 tại MVP Scope](10-MVP-Scope), [UF1–UF3 tại Critical User Flows](12-Critical-User-Flows).

| Evidence | Nguồn/câu hỏi và dòng | Finding | Need → Requirement → Story | Feature → Flow → Task | Issue thực tế |
|---|---|---|---|---|---|
| [E1](#e1) | SURVEY-23; P_B2/B4/B5/B6 (10 dòng P), O_B2/B4 (6 dòng O) | FIND01, FIND02 | N1/N2 → R1/R2 → US1/US2; hỗ trợ US3 | F1/F2 → UF1 → T-04/T-05/T-06; kiểm chứng T-01 | [#2 dữ liệu](https://github.com/HitDad/HitDad/issues/2), [#1 quyết định](https://github.com/HitDad/HitDad/issues/1), [#4 kế hoạch MVP](https://github.com/HitDad/HitDad/issues/4) |
| [E2](#e2) | P_B3, O_B3 | FIND03 | N2/N3 → R2/R4 → US2/US4 | F1/F3 → UF1/UF2 → T-05/T-07 | [#2](https://github.com/HitDad/HitDad/issues/2), [#4](https://github.com/HitDad/HitDad/issues/4) |
| [E3](#e3) | O_B5; U_F13 (16 dòng P/O, giữ cờ vượt giới hạn) | FIND07, FIND09 | N1 → R3 → US3 | F2 → UF1 → T-06 | [#2](https://github.com/HitDad/HitDad/issues/2), [#4](https://github.com/HitDad/HitDad/issues/4) |
| [E4](#e4) | O_D10A/B/D (6 dòng O) | FIND06, FIND08 | N3/N5 → R4/R7 → US4/US8 | F3/F5 → UF2/UF3 → T-07/T-10 | [#2](https://github.com/HitDad/HitDad/issues/2), [#4](https://github.com/HitDad/HitDad/issues/4) |
| [E5](#e5) | O_D10C (6 dòng O); U_E11 (16 dòng P/O) | FIND05 | N5/N7 → R7/R9 → US8/US10 | F5/F6 → UF3 → T-10/T-11 | [#2](https://github.com/HitDad/HitDad/issues/2), [#4](https://github.com/HitDad/HitDad/issues/4) |
| [E6](#e6) | U_E12 (16 dòng P/O) | FIND05 | N6 → R8 → US9 | F5 → UF3 → T-10 | [#2](https://github.com/HitDad/HitDad/issues/2), [#4](https://github.com/HitDad/HitDad/issues/4) |
| [E7](#e7) | P_C7/C8/C9/C10; O_C6/C7/C9 | FIND04 | N4 → R5/R6 → US5/US6/US7 | F4 → UF2 và luồng hỗ trợ Tier → T-08/T-09; kiểm chứng T-02 | [#1](https://github.com/HitDad/HitDad/issues/1), [#2](https://github.com/HitDad/HitDad/issues/2), [#4](https://github.com/HitDad/HitDad/issues/4) |

**Giới hạn của liên kết issue:** #1–#4 là các issue gói ASS1 đang tồn tại. #4 điều phối scope, stories, flows và backlog; **không phải issue triển khai riêng cho từng T-xx**. Bảng phân biệt mã task kế hoạch với issue thật, không trình bày T-01–T-12 như issue đã tạo hoặc công việc đã hoàn thành. Khi có issue triển khai, cập nhật URL từng task ở đây và Project Plan.

## Định nghĩa và cách kiểm tra từng E

### E1

**Lịch, thông tin trôi và ý định sử dụng.** Nguồn: [P: lịch và phản hồi](15-Survey-Anonymized-Data#p-schedule), [O: lịch và quân số](15-Survey-Anonymized-Data#o-schedule).

- P: R01, R02, R09, R11, R14, R16, R17, R20, R22, R23. O: R05, R10, R15, R18, R19, R21.
- P_B2: 8/10 từng lỡ/quên phản hồi 1–2 lần; O_B2: 6/6 đồng ý thông tin trôi.
- P_B6: 9/10 dùng Messenger/Zalo. P_B4: 8/10 và O_B4: 4/6 đồng ý khu vực thông tin riêng hữu ích.
- P_B5: 8/10 dự định dùng lịch/vote với hầu hết hoặc mọi trận.
- Mapping: FIND01 và FIND02. Đây là lời kể/ý kiến/ý định, chưa xác nhận adoption hoặc sẵn sàng cài app. Theo dõi H-A1 bằng T-01.

### E2

**Lệch phản hồi và người thực tế tham gia.** Nguồn: [P_B3](15-Survey-Anonymized-Data#p-schedule), [O_B3](15-Survey-Anonymized-Data#o-schedule), cùng tập dòng P/O của E1.

- P_B3: 6/10 chọn “đã vote nhưng không đến” là khó khăn lớn nhất; O_B3: 5/6 đồng ý khó ước tính quân số, 1/6 trung lập.
- Mapping: FIND03. Hỗ trợ tách vote khỏi attendance, chưa chứng minh self-check-in là cách tốt nhất hoặc nguyên nhân thời gian chờ A2.

### E3

**Quan tâm đến thông báo và giới hạn câu chọn tính năng.** Nguồn: [O_B5](15-Survey-Anonymized-Data#o-schedule), [U_F13 và cờ vượt giới hạn](15-Survey-Anonymized-Data#payment-and-features).

- O_B5: 6/6 đồng ý thông báo/nhắc chưa vote hữu ích.
- U_F13: 14/16 chọn thông báo; 9/16 chọn quá ba tính năng. Trong bảy phản hồi tuân thủ, 6/7 chọn thông báo.
- Mapping: FIND09 mô tả quan tâm; FIND07 ghi giới hạn. Không gọi kết quả là “top 3” hợp lệ, không suy ra push đã giảm bỏ lỡ lịch.

### E4

**Đầu vào attendance và công sức xử lý sau trận.** Nguồn: [O_D10A/B/D](15-Survey-Anonymized-Data#o-payment), R05, R10, R15, R18, R19, R21.

- O_D10A: 5/6 đồng ý lệch vote/có mặt làm bất tiện khi chia tiền, 1/6 trung lập.
- O_D10B: 4/6 đồng ý tự tính tiền giảm thao tác, 1/6 trung lập, 1/6 không đồng ý.
- O_D10D: 2/6 báo 5–10 phút, 3/6 báo 11–20 phút, 1/6 trên 20 phút; tổng 4/6 trên 10 phút.
- Mapping: FIND08 (đầu vào và tính tiền), FIND06 (thời gian). Đây là thời gian tự báo cho chuỗi xác định người, tính và theo dõi tiền; không phải thời gian đo thu đủ tiền, nhắc nợ hoặc chia đội.

### E5

**Minh bạch khoản đóng và theo dõi trạng thái.** Nguồn: [O_D10C](15-Survey-Anonymized-Data#o-payment), [U_E11](15-Survey-Anonymized-Data#payment-and-features).

- O_D10C: 6/6 đồng ý theo dõi đã/chưa trả hữu ích.
- U_E11: 13/16 đồng ý minh bạch tổng tiền, số người chia và khoản phải trả; 2 trung lập, 1 không đồng ý.
- Mapping: phần minh bạch/theo dõi của FIND05. Hỗ trợ US8/US10; chưa chứng minh giảm số lần nhắc, thu tiền nhanh hơn hoặc khả thi webhook A5.

### E6

**VietQR có sẵn số tiền.** Nguồn: [U_E12](15-Survey-Anonymized-Data#payment-and-features), 16 dòng P/O.

- 13/16 đồng ý tiện lợi, 1 trung lập, 2 không đồng ý.
- Mapping: phần VietQR của FIND05. Hỗ trợ US9 và F5; chưa xác nhận thanh toán thành công, tích hợp deeplink/ngân hàng hay tự động đối soát.

### E7

**Tier, minh bạch tiêu chí và chỉnh đội.** Nguồn: [P_C7/C8/C9/C10](15-Survey-Anonymized-Data#p-tier), [O_C6/C7/C9](15-Survey-Anonymized-Data#o-tier).

- Tier có thể giúp cân bằng: P 6 đồng ý/3 trung lập/1 phản đối; O 3/1/2.
- Muốn xem Tier bản thân và hiểu tiêu chí: P 7/2/1; O 4/2/0.
- Cho admin chỉnh đội: P 6/3/1; O 4/1/1. P_C10: 3/10 lo tiêu chí thiếu minh bạch.
- Mapping: FIND04. Hỗ trợ giải thích Tier và chỉnh đội, chưa xác nhận công bằng thực tế hoặc tiết kiệm thời gian A2. **Không có câu hỏi xác nhận cấm xem Tier người khác**; ranh giới quyền xem trong US7 là quyết định thiết kế cần review riêng.

## Giả định và phần bằng chứng còn thiếu

| Giả định | Bằng chứng hiện có | Quyết định hiện hành và bước kiểm chứng |
|---|---|---|
| H-A1 = A1 | E1/E2/E3; PILOT-SUM-01 | Investigate further; T-01 cần nguồn phân biệt tự thao tác/nhập hộ, số lần nhắc và dùng app so với mở link |
| H-A2 = A2 | E2/E7 và đội hình được nhóm báo cáo | Investigate further; T-02 cần mốc chờ người/chia đội/thủ môn/bóng lăn; không dùng điểm Tier thay số đo thời gian |
| H-A5 = A5 | E5/E6 chỉ hỗ trợ nhu cầu tiền/QR | Investigate further; T-03 cần điều kiện dịch vụ và thử nghiệm giao dịch. US10/T-11 giữ xác nhận thủ công; T-12 chỉ có điều kiện |

Tham chiếu quyết định hiện tại: [7.2 — ba giả định ưu tiên](07-Evidence-Evaluation-and-Decisions#72-quyết-định-đối-với-ba-giả-định-ưu-tiên), [7.4 — điều chỉnh chia đội](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier). Những phần còn thiếu được ghi là thiếu, không biến thành kết quả dương tính.
