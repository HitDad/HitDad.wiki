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

---

<!-- TV4-VERIFICATION-START -->
### 13.3. Verification checklist — xóa sau khi xác minh hoàn tất

**Phần tạm dành cho người verify. Sau khi xác minh và cập nhật đủ năm phần, xóa toàn bộ Mục 13.3 trước khi chốt báo cáo.** Cập nhật biên tập và tham chiếu Wiki ngày 19/10/2026; bảng khảo sát bên dưới giữ lần đối chiếu dữ liệu ngày 18/10/2026. Lần sửa tham chiếu này không thu thập thêm phản hồi khảo sát. Không đưa thông tin đăng nhập hoặc phản hồi cá nhân vào báo cáo/Wiki.

#### Các điểm cần xác minh trước khi bàn giao

| Mã | Nội dung cần xác minh | Đầu mối / bằng chứng cần có | Cách xử lý hiện tại |
|---|---|---|---|
| V01 | File yêu cầu ASS1 và giới hạn 20 trang; TV4 4–5 trang, tối đa thêm 1 trang nếu cần | Đề bài gốc, bản ghép toàn nhóm và định dạng A4 | Chưa xác nhận số trang thực tế của bản ghép; kiểm tra sau dàn trang. |
| V02 | E1–E7, N1–N7, R1–R9, US1–US10, F1–F6, UF1–UF3, T-01–T-12 dùng thống nhất | [Evidence Register](14-Evidence-Register) và bảng truy vết tại [User Stories](11-User-Stories) | Đối chiếu bộ mã với Evidence Register hiện hành; giữ T-08 cho chia/chỉnh đội và T-09/M1 cho Tier/quyền, đồng bộ chính sách xem Tier sau review. |
| V03 | Snapshot khảo sát có thêm dòng sau lần đọc 18/10 hay không; 23 phản hồi có trùng người không | B: bảng dữ liệu gốc và phương pháp kiểm tra trùng | Giữ mốc dữ liệu rõ ràng; gọi là phản hồi, không gọi 23 người duy nhất. |
| V04 | Q13 chọn tối đa 3; lịch sử sửa form và câu/cột trùng tên | A/B: cấu hình, lịch sử form nếu có | Giữ dữ liệu gốc; không gọi số đếm là top 3, không tự cắt lựa chọn hoặc loại toàn bộ hàng. |
| V05 | Thống nhất phạm vi pilot, thời gian, người tham gia, khách, số tiền và ai thao tác | B: [phạm vi pilot chưa thống nhất](16-Pilot-Evidence#phạm-vi-pilot-chưa-thống-nhất) và register từng session | Các nguồn ghi tổng khác nhau; chưa chọn một tổng số để tính tỷ lệ, không suy adoption từ thao tác nhập hộ. |
| V06 | Mapping E1–E7 với FIND01–FIND09, H-A1/H-A2/H-A5 và mẫu số khảo sát | A/B: [Evidence Register](14-Evidence-Register) | Dùng mapping hiện hành tại Evidence Register; không suy E1 = FIND01 theo thứ tự hoặc nhầm mã giả định trong Gói B cũ. |
| V07 | Insights, mobile rationale và Canvas có làm thay đổi scope không | C: đầu ra theo issue #3; A/B/C review | Chưa có đầu ra C để kết luận đã match toàn bộ A/B/C. |
| V08 | Đồng bộ quyết định thanh toán, quyền xem Tier và liên kết truy vết | A: [§7.2/A5](07-Evidence-Evaluation-and-Decisions#a5--khả-năng-xác-nhận-thanh-toán-tự-động); [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier); [Evidence Register](14-Evidence-Register) | Xác nhận thủ công cơ bản, webhook có điều kiện; quyền xem Tier người khác còn cần review, chưa mặc định chỉ xem Tier bản thân. |
| V09 | Mức triển khai Web theo role và API: check-in, chỉnh tay, Tier, push, webhook | Kiểm tra read-only mã/API hoặc kế hoạch test được cho phép | Chỉ ghi nhận UI đã quan sát; chưa thao tác ghi hay khẳng định backend hoạt động. |
| V10 | Effort, nguồn lực, thời lượng M0–M4 và owner cá nhân | Nhóm trưởng và dev review ước lượng; lịch triển khai | Điểm là ước lượng TV4; bảng task gán vai trò. T-09 thuộc M1, phụ thuộc T-04; T-08 phụ thuộc T-07/T-09; xác nhận lại cùng dev và A. |
| V11 | Ngưỡng đạt T-01/T-02/T-03 và cách đo trước/sau | A/B: [§4.3](04-Evidence-Plan#43-a1--mức-độ-chấp-nhận-của-thành-viên), [§4.4](04-Evidence-Plan#44-a2--nguyên-nhân-thời-gian-chờ-tại-sân) và [§4.5](04-Evidence-Plan#45-a5--khả-năng-xác-nhận-thanh-toán-tự-động) | Giữ thử nghiệm ở Backlog; quy mô 4 trận là đề xuất TV4 cần chốt, không phải số trận được quy định trong Evidence Plan hiện hành. |
| V12 | Nhiều khung giờ có cần cho mobile; thay giờ xử lý vote cũ thế nào | A/C, người tổ chức; hành vi Web làm tham chiếu | Không tự mang mọi chức năng Web sang mobile; làm rõ quy tắc trước thiết kế chi tiết F1. |
| V13 | Khách vãng lai, đến muộn, miễn/giảm, làm tròn, thay attendance sau thanh toán | Người tổ chức và B: tình huống thực tế, quy tắc tính được duyệt | Giữ kiểm tra tổng tiền và bước rà soát; chưa tự chọn công thức hay số khách. |
| V14 | Chia Tier, thiếu thủ môn, điểm công bằng và tác động thời gian | Người tổ chức; kết quả T-02; [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier) | Không suy cân điểm là công bằng thực tế hay giảm thời gian chết. |
| V15 | Khả thi callback, bảo mật, chống trùng, dữ liệu đối chiếu và fallback | Tích hợp/Backend: kết quả T-03 theo H-A5 | QR/quét/báo chuyển không phải xác nhận ngân hàng; giữ đối soát thủ công. |
| V16 | Review chéo B, nhóm trưởng, quyền truy cập nguồn, link và Mermaid khi ghép Wiki | Người phụ trách và nhóm trưởng | Đã đồng bộ 5 trang TV4 trên Wiki; còn chờ review và verify nội dung. |

#### Kết quả rà soát ngữ nghĩa ngày 19/10/2026

- Giữ năm đầu ra D01–D05; gom nội dung verify, bàn giao và bảng khảo sát chi tiết ở cuối Project Plan để xóa sau khi hoàn tất xác minh.
- Làm rõ N6: số tiền phải trả, căn cứ tính, người nhận và QR đúng thông tin.
- Tách thiết lập Tier/quyền (T-09/M1) khỏi chia/chỉnh đội theo trận (T-08/M3); cập nhật phụ thuộc và bảng traceability.
- Sửa US4/US8 để không tự đồng nhất báo có mặt với việc đã xác nhận danh sách chịu tiền.
- Sửa UF3/US10: admin đối soát độc lập với báo chuyển; phân biệt chuyển tiền, báo chuyển và xác nhận đã nhận.
- Thống nhất ranh giới đổi JOIN/LEAVE: trận còn mở và chưa hết hạn; làm rõ trạng thái đóng vote trong UF1.
- Giữ bảng traceability Evidence → Need → Requirement → Story → Feature → Flow → Task và ba sơ đồ Mermaid.
- Giữ các giới hạn nghiên cứu ảnh hưởng kết luận ngay trong báo cáo; không biến kế hoạch hay yêu cầu mobile thành kết quả đã triển khai.
- Tài liệu “bản cuối” là cách trình bày báo cáo, không thay thế phê duyệt phạm vi của nhóm hoặc chứng minh test đã đạt.

#### Checklist bàn giao và review theo issue #4 — dành cho người verify

| Đầu việc ASS1 | Đầu mối theo phân công GitHub | Trạng thái của bản bàn giao này |
|---|---|---|
| D01–D05 | Tôn Văn Gia Bảo | Đã đồng bộ bản Markdown lên 5 trang Wiki; chưa đề nghị Done |
| Evidence IDs, nguồn, mẫu số, 5 session/2 trận, tự thao tác/nhập hộ | Nguyễn Tăng Vũ — B, issue #2; D review chéo B | Chờ B chốt register và nhận xét; không coi ghi chú lỗi là review đã được xử lý |
| Decisions và nối chuỗi truy vết | Vũ Đức Thắng — A, issue #1 | Có file nguồn; cần A xác nhận bộ mã và liên kết cuối |
| Insights, mobile rationale và Canvas | Phạm Xuân Vũ — C, issue #3 | Chưa nhận bản đầu ra để chốt phạm vi |
| Owner phát triển, Project, verify và tích hợp | Nguyễn Bảo Thiên — nhóm trưởng | Chờ chốt phân công/verify; D không tự giao việc thay nhóm trưởng |

Năm đích bàn giao đã có khung Wiki: [D01](https://github.com/HitDad/HitDad/wiki/09-Impact-Effort-Matrix), [D02](https://github.com/HitDad/HitDad/wiki/10-MVP-Scope), [D03](https://github.com/HitDad/HitDad/wiki/11-User-Stories), [D04](https://github.com/HitDad/HitDad/wiki/12-Critical-User-Flows), [D05](https://github.com/HitDad/HitDad/wiki/13-Project-Plan). Năm trang đã được đồng bộ ngày 19/10/2026. Sau khi hoàn tất verify, xóa phần verification, kiểm tra Mermaid/nguồn/link và cập nhật bàn giao theo quy trình nhóm; chỉ Done sau xử lý nhận xét B và nhóm trưởng xác nhận. T-01–T-12 bàn giao để nhóm trưởng phân rã, không đồng nhất với năm issue phân công ASS1.

---

#### Đồng bộ nguồn A/B/C và ghép bài

- Nguồn điều phối hiện hành: README và issues #1–#4, đọc 18/10/2026. Hạn gói 19/10, hạn nộp 20/10 theo nhóm; không còn dùng hạn gốc 15/10 làm lịch vận hành.
- Pilot: đối chiếu [phạm vi pilot chưa thống nhất](16-Pilot-Evidence#phạm-vi-pilot-chưa-thống-nhất) thay vì chọn một tổng số từ các báo cáo. B cần kiểm tra register từng session, ngày, người tham gia, khoản được xác nhận, ai thao tác và log còn thiếu. Bốn trận mới ở T-01 là quy mô thử nghiệm TV4 đề xuất, không phải dữ liệu pilot hoặc quy mô do Evidence Plan hiện hành ấn định.
- Khảo sát: snapshot 23 phản hồi được định nghĩa tại [Evidence Register](14-Evidence-Register) và [Survey Anonymized Data](15-Survey-Anonymized-Data). Dùng FIND01–FIND09 cho findings; F1–F6 cho features; H-A1/H-A2/H-A5 tương ứng A1/A2/A5. Không dùng mẫu số hoặc mã giả định của Gói B cũ thay cho mapping hiện hành.
- Tham chiếu quyết định hiện hành: [§7.2/A5](07-Evidence-Evaluation-and-Decisions#a5--khả-năng-xác-nhận-thanh-toán-tự-động) cho xác nhận tiền; [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier) cho chia đội và review quyền xem Tier; [§7.5](07-Evidence-Evaluation-and-Decisions#75-tổng-hợp-thay-đổi-đối-với-dự-án) cho tổng hợp hướng xử lý. Bảng truy vết và định nghĩa E1–E7 nằm tại [Evidence Register](14-Evidence-Register). Chỉ cập nhật các trang TV4 (09–13).


#### Bảng đối chiếu khảo sát

Nguồn: bảng phản hồi gốc đọc ngày 18/10/2026, dòng mới nhất 17/10/2026 09:23:31. “Đồng ý” dưới đây gộp mức 4 và 5, trừ khi ghi rõ “hoàn toàn đồng ý”. Đọc theo vai trò + nội dung câu + vị trí cột, vì nhiều câu trùng số/tên. Các ô trống do phân nhánh không tính là phản đối. Số liệu chỉ mô tả mẫu hiện có.

| Nội dung | Kết quả đọc trực tiếp | Đối chiếu / giới hạn |
|---|---|---|
| Tổng và nhánh | 23 = 10 người chơi + 6 người tổ chức + 7 không chơi | Khớp TV1; các câu đầu nhánh và câu thanh toán chung phân bổ đúng theo vai trò trong dữ liệu đọc. |
| Người chơi bỏ lỡ lịch trong 3 tháng | 8/10 chọn 1–2 lần; 2/10 chưa từng | Khớp E1. |
| Công cụ hiện tại của người chơi | 9/10 Messenger/Zalo; 1/10 ghi chú thủ công | Khớp TV1; không coi chuyển app đã được chấp nhận. |
| Khó khăn lớn nhất khi chốt người | 6/10 chọn đã vote nhưng không đến | Khớp E2; chỉ phản ánh lựa chọn trong mẫu. |
| Người tổ chức: tin trôi / khó ước tính quân số | 6/6 đồng ý tin trôi; 5/6 đồng ý khó ước tính, 1/6 trung lập | Khớp E1/E2. |
| Lệch vote/có mặt gây bất tiện chia tiền | 5/6 hoàn toàn đồng ý; 1/6 trung lập | Khớp E4. |
| Thời gian chuỗi xác định người, tính và theo dõi tiền | 2/6: 5–10 phút; 3/6: 11–20 phút; 1/6: trên 20 phút | 4/6 trên 10 phút, khớp E4; không đo thời gian chết/chia đội hoặc thời gian thu đủ tiền. |
| Tự tính tiền từ attendance | 4/6 hoàn toàn đồng ý; 1 trung lập; 1 không đồng ý | Không có đồng thuận tuyệt đối về tự động hóa. |
| Theo dõi đã/chưa trả | 6/6 người tổ chức đồng ý | Khớp E5; chưa chứng minh tiết kiệm thời gian thực. |
| Minh bạch khoản / QR | Mỗi câu có 13/16 đồng ý; minh bạch có 2 trung lập, 1 hoàn toàn không đồng ý; QR có 1 trung lập, 2 không đồng ý | Khớp E5/E6; giữ cả ý kiến trái chiều. |
| Ý định dùng lịch/vote | 8/10 mọi/hầu hết trận; 1 một số trận; 1 hiếm khi | Khớp TV1; không phải adoption. |
| Tier giúp cân bằng | Người chơi: 6/10 đồng ý, 3 trung lập, 1 hoàn toàn không đồng ý; tổ chức: 3/6 đồng ý, 1 trung lập, 2 không đồng ý | Đối chiếu [E7](14-Evidence-Register#e7) và [§7.4](07-Evidence-Evaluation-and-Decisions#74-điều-chỉnh-tính-năng-chia-đội-theo-tier); không kết luận thuật toán công bằng thực tế. |
| Muốn admin chỉnh đội | 6/10 người chơi và 4/6 người tổ chức đồng ý | Khớp E7; người chơi còn 3 trung lập/1 phản đối, tổ chức 1 trung lập/1 phản đối. |
| Lo ngại tiêu chí Tier không minh bạch | 3/10 người chơi | Đối chiếu [E7](14-Evidence-Register#e7). |
| Q13: thông báo / chia tiền / Tier | 14/16, 10/16, 5/16 lượt chọn; 9/16 phản hồi quá 3 lựa chọn | Số đếm khớp TV1, nhưng không hợp lệ để gọi là xếp hạng top 3. Trong 7 phản hồi tuân thủ: thông báo 6/7, chia tiền 3/7, Tier 0/7; chỉ là phân tích nhạy cảm nhỏ, không dùng để bác bỏ nhu cầu Tier. |
| Peer feedback | 2/7 sẵn sàng sử dụng; 5/7 trung lập; 3/7 đồng ý tách tác vụ khỏi chat, 2 trung lập, 2 không đồng ý | Khớp TV1; nhóm không chơi không tương đương người dùng mục tiêu và không đủ để quy nguyên nhân khác biệt cho quan hệ với nhóm. |

Hai câu mở cần giữ đúng nguồn/ngữ nghĩa: đề xuất waitlist/slot vãng lai và lo Tier làm mất lòng nằm ở nhánh không chơi bóng. Câu nói đá bóng mệt và tốn hai tiếng không phải phép đo thời gian chết tại sân hoặc thời gian chia đội, nên không dùng để xác nhận H-A2. Không suy có lỗi/đổi phiên bản form chỉ từ cột trùng tên; lịch sử sửa form vẫn cần nhóm xác nhận.

Kết quả đối chiếu không yêu cầu đổi F1–F6 hoặc điểm Impact/Effort ngay: các số chính khớp, nhưng quyết định giữ/hoãn vẫn phải kết hợp hành vi pilot, nguồn lực và review A/B/C. Các thử nghiệm A1/A2/A5, khả thi webhook và hiệu quả tiết kiệm thời gian chưa được khảo sát này chứng minh.
<!-- TV4-VERIFICATION-END -->