# 11. User Stories

[Impact–Effort Matrix](09-Impact-Effort-Matrix) · [MVP Scope](10-MVP-Scope) · [User Stories](11-User-Stories) · [Critical User Flows](12-Critical-User-Flows) · [Project Plan](13-Project-Plan)

[Nguồn E1–E7 và bảng truy vết đầy đủ](14-Evidence-Register) · [Dữ liệu khảo sát ẩn danh](15-Survey-Anonymized-Data) · [Báo cáo pilot và dữ liệu còn thiếu](16-Pilot-Evidence)

E1–E7 là nhóm bằng chứng, FINDxx là phát hiện tại Research; mapping được định nghĩa trong Evidence Register. H-A1/H-A2/H-A5 tương ứng A1/A2/A5. Bảng truy vết không coi giả thuyết là kết quả nghiên cứu.

N1: biết lịch kịp thời; N2: biết quân số dự kiến; N3: xác định người thực sự có mặt; N4: có đội hình hợp lý và hiểu cách xếp Tier/chia đội; N5: tính chính xác số tiền từng người phải trả.

**N6: Thành viên biết mình phải trả bao nhiêu, vì sao ra số tiền đó và cần chuyển cho ai; có mã QR chứa đúng thông tin người nhận và số tiền để hạn chế nhập lại, nhập sai khi chuyển khoản.** Nhu cầu này được cụ thể hóa ở US8/US9 và F5.

N7: giảm công sức theo dõi và đối chiếu thanh toán; vẫn sử dụng đối soát thủ công khi H-A5 chưa được xác thực.

| ID / yêu cầu | User story | Tiêu chí chấp nhận trọng yếu |
|---|---|---|
| US1 / R1 | Là người tổ chức, tôi muốn tạo lịch rõ thời gian, sân và hạn vote để thành viên có nơi xem thông tin thống nhất. | Chỉ admin tạo/sửa; kiểm tra các trường thời gian, sân và hạn vote; thành viên thấy trạng thái hiện hành; lỗi lưu phải được thông báo. |
| US2 / R2 | Là thành viên, tôi muốn chọn JOIN hoặc LEAVE để người tổ chức biết dự định tham gia của tôi. | Mỗi thành viên có một trạng thái hiện hành; được đổi khi trận còn mở và chưa hết hạn; chốt/hủy chặn thay đổi; JOIN không được tính là xác nhận có mặt. |
| US3 / R3 | Là thành viên, tôi muốn được báo trận mới và nhắc khi chưa vote để ít bỏ lỡ lịch. | Mở đúng trận; dừng nhắc khi đã vote, hết hạn hoặc trận đã chốt/hủy; xử lý từ chối quyền, vẫn xem lịch trong app. |
| US4 / R4 | Là thành viên, tôi muốn báo có mặt nhanh tại sân để người tổ chức có căn cứ chia đội và xác định danh sách chịu tiền. | Không ghi trùng người; admin xác nhận danh sách có mặt; phân biệt chưa đến/vắng và ghi nhận khách; lỗi lưu giữ trạng thái cũ. |
| US5 / R5 | Là người tổ chức, tôi muốn chia đội từ người có mặt để giảm thao tác và có đội hình hợp lý. | Không đưa người vắng vào đội; quy tắc Tier/thủ môn rõ; thiếu người hoặc thủ môn phải báo và cho admin xử lý. |
| US6 / R6 | Là người tổ chức, tôi muốn chỉnh đội khi kết quả chưa hợp lý để phản ánh tình hình thực tế tại sân. | Chỉ admin chỉnh; không trùng/bỏ sót người trong danh sách có mặt đã xác nhận; xem lại trước công bố. |
| US7 / R6 | Là thành viên, tôi muốn xem Tier của mình và tiêu chí để hiểu cách xếp hạng. | Thành viên có thể xem Tier của mình và tiêu chí độc lập với buổi đá; quyền xem Tier người khác cần review theo [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier); UI/API áp dụng chính sách phân quyền được nhóm chốt. |
| US8 / R7 | Là người tổ chức, tôi muốn xác nhận danh sách chịu tiền và nhập tổng chi phí để app tính số tiền từng người phải trả. | Danh sách chịu tiền dựa trên người thực tế tham gia; chặn danh sách rỗng, tiền âm/rỗng; có cách tính, tổng các khoản khớp tổng chi phí; sửa đầu vào phải rà soát lại. |
| US9 / R8 | Là thành viên, tôi muốn có QR đúng người nhận và số tiền để giảm nhập lại khi chuyển khoản. | Hiển thị số tiền và cách tính; QR khớp người nhận và số tiền; có thông tin chuyển khoản khi QR không dùng được; quét QR không tự xác nhận thanh toán. |
| US10 / R9 | Là người tổ chức, tôi muốn thấy ai đã/chưa được xác nhận thanh toán để giảm dò và nhắc từng người. | Tách chờ chuyển/đã báo chuyển/đã xác nhận; chỉ admin xác nhận thủ công sau đối chiếu, không bắt buộc thành viên báo trước; webhook có điều kiện và chống xác nhận trùng. |

Các tiêu chí chấp nhận định hướng thiết kế và kiểm thử. Bảng sau nối bằng chứng và giả thuyết của TV1 với nhu cầu, yêu cầu, tính năng, luồng và công việc phát triển.

| Evidence / giả thuyết | Need → Requirement → Story | MVP → Flow → Task | Issue thực tế |
|---|---|---|---|
| [E1](14-Evidence-Register#e1)/[E2](14-Evidence-Register#e2), H-A1 | N1/N2 → R1/R2 → US1/US2 | F1 → UF1 → T-04/T-05 | [#2: bằng chứng](https://github.com/HitDad/HitDad/issues/2), [#4: scope và kế hoạch](https://github.com/HitDad/HitDad/issues/4) |
| [E1](14-Evidence-Register#e1)/[E3](14-Evidence-Register#e3) (giới hạn Q13) | N1 → R3 → US3 | F2 → UF1 → T-06 | [#2: bằng chứng](https://github.com/HitDad/HitDad/issues/2), [#4: scope và kế hoạch](https://github.com/HitDad/HitDad/issues/4) |
| [E2](14-Evidence-Register#e2)/[E4](14-Evidence-Register#e4) | N3 → R4 → US4 | F3 → UF2 → T-07 | [#2: bằng chứng](https://github.com/HitDad/HitDad/issues/2), [#4: scope và kế hoạch](https://github.com/HitDad/HitDad/issues/4) |
| [E7](14-Evidence-Register#e7), H-A2; quyết định [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier) | N4 → R5/R6 → US5/US6 | F4 → UF2 → T-02/T-08 | [#2: bằng chứng](https://github.com/HitDad/HitDad/issues/2), [#4: scope và kế hoạch](https://github.com/HitDad/HitDad/issues/4) |
| [E7](14-Evidence-Register#e7); quyết định [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier) | N4 → R6 → US7 | F4 → Luồng hỗ trợ Tier cho UF2 → T-04/T-09 | [#2: bằng chứng](https://github.com/HitDad/HitDad/issues/2), [#4: scope và kế hoạch](https://github.com/HitDad/HitDad/issues/4) |
| [E4](14-Evidence-Register#e4)/[E5](14-Evidence-Register#e5)/[E6](14-Evidence-Register#e6) | N5/N6 → R7/R8 → US8/US9 | F5 → UF3 → T-10 | [#2: bằng chứng](https://github.com/HitDad/HitDad/issues/2), [#4: scope và kế hoạch](https://github.com/HitDad/HitDad/issues/4) |
| [E5](14-Evidence-Register#e5), H-A5 | N7 → R9 → US10 | F6 → UF3 → T-03/T-11/T-12 | [#2: bằng chứng](https://github.com/HitDad/HitDad/issues/2), [#4: scope và kế hoạch](https://github.com/HitDad/HitDad/issues/4) |

Issue #4 là gói lập kế hoạch MVP hiện hữu, chưa phải issue triển khai riêng cho từng T-xx. Task T-04–T-12 được định nghĩa tại [Project Plan](13-Project-Plan). [Issue #1](https://github.com/HitDad/HitDad/issues/1) điều phối quyết định và truy vết. Khi tạo issue triển khai, thay liên kết điều phối bằng URL tương ứng; không đánh dấu task hoàn thành chỉ vì đã có bảng này.

E7 hỗ trợ xem Tier bản thân, hiểu tiêu chí và chỉnh đội. Phương án “chỉ xem Tier của mình” còn cần review theo [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier) và [E7](14-Evidence-Register#e7), chưa phải quyết định đã chốt hoặc yêu cầu được khảo sát xác nhận. H-A2 cần đo thời gian qua T-02; H-A5 cần kiểm chứng kỹ thuật T-03 trước phần webhook T-12.
