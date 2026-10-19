# 15. Survey Anonymized Data

[Research](05-User-and-Market-Research) · [Evidence Register và truy vết](14-Evidence-Register) · [Pilot Evidence](16-Pilot-Evidence)

## Phạm vi và xử lý dữ liệu

Đây là bản trích các câu trả lời đóng từ bảng phản hồi khảo sát, đối chiếu ngày **19/10/2026**. Snapshot có **23 phản hồi**, thu từ **07–17/10/2026**, dòng mới nhất của nguồn lúc 09:23:31 ngày 17/10. Có 10 phản hồi người chơi (P), 6 người vừa chơi vừa tổ chức (O), 7 người không chơi bóng (C). Đây là số phản hồi, chưa xác nhận là 23 cá nhân duy nhất.

Mỗi R01–R23 ứng với một dòng phản hồi theo thứ tự nguồn tại snapshot này. Mã chỉ xác định dòng, không xác định danh tính và không liên kết tới tài khoản pilot. Không sắp xếp lại hoặc gán lại mã khi cập nhật snapshot.

- Bỏ timestamp từng phản hồi, mọi câu trả lời mở và nội dung tự nhập ở lựa chọn “Khác”. Không xuất tên, email, số điện thoại hoặc mã thành viên.
- Giữ câu trả lời đóng, vai trò, các ý kiến trái chiều và lựa chọn Q13 vượt giới hạn. Không tự loại dòng hoặc cắt lựa chọn để làm đẹp kết quả.
- Thang 1–5 giữ số gốc: 1 hoàn toàn không đồng ý, 2 không đồng ý, 3 trung lập, 4 đồng ý, 5 hoàn toàn đồng ý. “Đồng ý” trong báo cáo là mức 4 hoặc 5.
- `NA` nghĩa là không có câu trả lời theo phân nhánh, không phải phản đối hoặc số 0. Các bảng từng vai trò chỉ hiển thị câu hỏi thuộc nhánh đó.
- Mẫu thuận tiện; ý kiến/ý định không chứng minh hành vi cài app, tự thao tác, tiết kiệm thời gian hoặc xác nhận ngân hàng.

Nguồn quản lý: Google Sheets ID `1yScsi_xZYHFhodyNv95qw-Btmjvi7PikFpsOrkJTxho`, tab `1050089734`. Bản công khai này không yêu cầu quyền truy cập bảng gốc. Có thể đọc nội dung bảng hỏi qua [Form ở chế độ trả lời](https://docs.google.com/forms/d/156W0eNePpj9ySMyq7op0R5h41ZngfAHkuuAT4jatQaY/viewform); không cần gửi phản hồi để đọc bằng chứng ở đây.

## Từ điển câu hỏi

Các mã có tiền tố vai trò vì Form lặp số/tên câu hỏi giữa các nhánh. Cột nguồn dưới đây là vị trí trong bản CSV, với A là timestamp và B là vai trò. Không suy có lỗi lịch sử sửa Form chỉ từ việc tiêu đề trùng nhau.


| Mã | Nhánh | Cột nguồn | Câu hỏi trong Form |
| --- | --- | --- | --- |
| P_B2 | Người chơi | C | Câu 2. Trong 3 tháng gần đây, bạn đã bỏ lỡ hoặc quên phản hồi lịch đá vì thông tin bị trôi trong group chat bao nhiêu lần? |
| P_B3 | Người chơi | D | Câu 3. Theo bạn, tình huống nào gây khó khăn nhất khi CLB chốt danh sách người tham gia? |
| P_B4 | Người chơi | E | Câu 4. Tôi thấy hữu ích nếu app có một khu vực riêng hiển thị rõ trận sắp tới, bao gồm thời gian, sân bóng, số người đã đăng ký và danh sách người tham gia. |
| P_B5 | Người chơi | F | Câu 5. Nếu CLB sử dụng HitDad, bạn có khả năng dùng chức năng xem lịch trận và vote tham gia với tần suất nào? |
| P_B6 | Người chơi | AI | Câu 6. CLB của bạn hiện sử dụng công cụ nào để tổ chức trận và theo dõi người tham gia? |
| P_C7 | Người chơi | G | Câu 7. Tôi cho rằng việc chia đội dựa trên Tier trình độ của từng thành viên (ví dụ S/A/B/C/D) có thể tạo ra hai đội cân bằng hơn so với chia hoàn toàn theo cảm tính. |
| P_C8 | Người chơi | H | Câu 8. Tôi muốn có thể xem Tier hiện tại của mình và hiểu các yếu tố được dùng để xác định Tier đó. |
| P_C9 | Người chơi | I | Câu 9. Nếu thuật toán đưa ra kết quả nhưng những người có mặt tại sân nhận thấy hai đội vẫn chưa cân bằng, tôi thấy hợp lý khi người tổ chức được phép điều chỉnh đội thủ công. |
| P_C10 | Người chơi | AJ | Câu 10. Điều gì khiến bạn lo ngại nhất khi ứng dụng sử dụng Tier để hỗ trợ chia đội? |
| O_B2 | Người tổ chức | J | Câu 2. Thông tin lịch đá hoặc poll/vote trong group chat đôi khi dễ bị trôi giữa các tin nhắn khác, khiến tôi có thể bỏ lỡ hoặc quên phản hồi. |
| O_B3 | Người tổ chức | K | Câu 3. Việc có người quên vote, không vote nhưng vẫn đến sân, hoặc đã vote nhưng hủy sát giờ gây khó khăn cho việc ước tính chính xác số người sẽ tham gia. |
| O_B4 | Người tổ chức | L | Câu 4. Tôi thấy hữu ích nếu app có một khu vực riêng hiển thị rõ trận sắp tới, bao gồm thời gian, sân bóng, số người đã đăng ký và danh sách người tham gia. |
| O_B5 | Người tổ chức | M | Câu 5. Tôi thấy hữu ích nếu app gửi thông báo khi có trận mới hoặc nhắc tôi khi sắp đến hạn nhưng tôi vẫn chưa vote tham gia. |
| O_C6 | Người tổ chức | N | Câu 6. Tôi cho rằng việc chia đội dựa trên Tier trình độ của từng thành viên (ví dụ S/A/B/C/D) có thể tạo ra hai đội cân bằng hơn so với chia hoàn toàn theo cảm tính. |
| O_C7 | Người tổ chức | O | Câu 7. Tôi muốn có thể xem Tier hiện tại của mình và hiểu các yếu tố được dùng để xác định Tier đó. |
| O_C9 | Người tổ chức | P | Câu 9. Nếu thuật toán đưa ra kết quả nhưng những người có mặt tại sân nhận thấy hai đội vẫn chưa cân bằng, tôi thấy hợp lý khi người tổ chức được phép điều chỉnh đội thủ công. |
| O_D10A | Người tổ chức | Q | Câu 10A. Việc danh sách người vote trước trận khác với số người thực sự có mặt khiến việc tính và chia tiền sân sau trận trở nên bất tiện. |
| O_D10B | Người tổ chức | R | Câu 10B. Nếu sau trận app tự sử dụng danh sách đã điểm danh và tổng tiền sân thực tế để tính số tiền mỗi người cần trả, điều đó sẽ giúp tôi giảm thao tác tính toán thủ công. |
| O_D10C | Người tổ chức | S | Câu 10C. Việc app theo dõi rõ ai đã thanh toán và ai chưa thanh toán sẽ giúp tôi tiết kiệm thời gian kiểm tra và nhắc tiền. |
| O_D10D | Người tổ chức | AK | Câu 10D. Trung bình sau mỗi trận, bạn mất bao lâu để xác định người thực sự có mặt, tính tiền sân và theo dõi thanh toán? |
| U_E11 | Người chơi + người tổ chức | T | Câu 11. Tôi thấy hữu ích khi sau trận mỗi người có thể xem rõ tổng tiền sân, số người được chia tiền và số tiền mình cần trả. |
| U_E12 | Người chơi + người tổ chức | U | Câu 12. Tôi thấy tiện lợi nếu app tạo sẵn mã VietQR với đúng số tiền cần thanh toán sau khi tiền sân được chốt. |
| U_F13 | Người chơi + người tổ chức | V | Câu 13. Nếu sử dụng ứng dụng di động cho CLB, hãy chọn tối đa 3 tính năng bạn cho là quan trọng nhất. |
| C_A1 | Không chơi bóng | Y | Câu 1. Sau khi đọc mô tả, tôi hiểu rõ vấn đề mà ứng dụng đang muốn giải quyết trong việc tổ chức các buổi đá bóng. |
| C_A2 | Không chơi bóng | Z | Câu 2. Việc tách các tác vụ như thông báo lịch, vote tham gia, điểm danh, chia đội và thanh toán khỏi group chat sang một ứng dụng riêng là một hướng giải quyết hợp lý. |
| C_A3 | Không chơi bóng | AA | Câu 3. Tôi thấy việc có một nơi riêng để xem lịch trận, địa điểm, số người đăng ký và trạng thái tham gia sẽ giúp thông tin dễ theo dõi hơn so với chỉ sử dụng group chat. |
| C_A4 | Không chơi bóng | AB | Câu 4. Tính năng gửi thông báo khi có trận mới hoặc nhắc người dùng chưa vote là một tính năng phù hợp với ứng dụng mobile. |
| C_A5 | Không chơi bóng | AC | Câu 5. Việc sử dụng Tier để đánh giá trình độ từ đó hỗ trợ chia hai đội cân bằng là một cách tiếp cận hợp lý. |
| C_A6 | Không chơi bóng | AD | Câu 6. Việc hiển thị rõ cách chia đội và mức độ cân bằng giữa hai đội sẽ giúp kết quả của thuật toán dễ được chấp nhận hơn. |
| C_A7 | Không chơi bóng | AE | Câu 7. Việc tự động tính số tiền mỗi người cần trả và theo dõi trạng thái đã trả/chưa trả là một tính năng có giá trị đối với người tổ chức trận. |
| C_A8 | Không chơi bóng | AF | Câu 8. Nếu tôi tham gia một CLB có cách tổ chức tương tự, tôi sẵn sàng sử dụng ứng dụng này cho các tác vụ quản lý trận đấu nội bộ |


## p-schedule

Người chơi: lịch và phản hồi. Các dòng: R01, R02, R09, R11, R14, R16, R17, R20, R22, R23.


| Dòng | P_B2 | P_B3 | P_B4 | P_B5 | P_B6 |
| --- | --- | --- | --- | --- | --- |
| R01 | 1-2 lần | Thành viên quên vote | 4 | Với mọi trận | Messenger/Zalo |
| R02 | 1-2 lần | Đã vote nhưng không đến | 4 | Hiếm khi | Messenger/Zalo |
| R09 | Chưa từng | CLB của tôi ít gặp các tình huống trên | 4 | Chỉ với một số trận | Messenger/Zalo |
| R11 | Chưa từng | Đã vote nhưng không đến | 3 | Với hầu hết các trận | Ghi chú hoặc danh sách thủ công |
| R14 | 1-2 lần | Không vote nhưng vẫn đến sân | 3 | Với hầu hết các trận | Messenger/Zalo |
| R16 | 1-2 lần | Đã vote nhưng không đến | 5 | Với mọi trận | Messenger/Zalo |
| R17 | 1-2 lần | Thành viên quên vote | 5 | Với hầu hết các trận | Messenger/Zalo |
| R20 | 1-2 lần | Đã vote nhưng không đến | 5 | Với mọi trận | Messenger/Zalo |
| R22 | 1-2 lần | Đã vote nhưng không đến | 5 | Với hầu hết các trận | Messenger/Zalo |
| R23 | 1-2 lần | Đã vote nhưng không đến | 5 | Với hầu hết các trận | Messenger/Zalo |


## p-tier

Người chơi: Tier và điều chỉnh đội. Các dòng: R01, R02, R09, R11, R14, R16, R17, R20, R22, R23.


| Dòng | P_C7 | P_C8 | P_C9 | P_C10 |
| --- | --- | --- | --- | --- |
| R01 | 5 | 4 | 5 | Tier không phản ánh đúng trình độ |
| R02 | 3 | 3 | 3 | Tiêu chí xếp Tier không minh bạch |
| R09 | 3 | 4 | 4 | Tôi không có lo ngại đáng kể |
| R11 | 5 | 5 | 4 | Tiêu chí xếp Tier không minh bạch |
| R14 | 3 | 3 | 3 | Tôi không có lo ngại đáng kể |
| R16 | 5 | 5 | 3 | Thành viên có thể cảm thấy bị đánh giá |
| R17 | 5 | 5 | 5 | Tôi không có lo ngại đáng kể |
| R20 | 5 | 5 | 4 | Tôi không có lo ngại đáng kể |
| R22 | 4 | 4 | 4 | Khác (đã bỏ nội dung tự nhập) |
| R23 | 1 | 1 | 1 | Tiêu chí xếp Tier không minh bạch |


## o-schedule

Người tổ chức: lịch và quân số. Các dòng: R05, R10, R15, R18, R19, R21.


| Dòng | O_B2 | O_B3 | O_B4 | O_B5 |
| --- | --- | --- | --- | --- |
| R05 | 5 | 5 | 3 | 4 |
| R10 | 4 | 4 | 3 | 4 |
| R15 | 4 | 4 | 4 | 4 |
| R18 | 4 | 3 | 5 | 5 |
| R19 | 5 | 5 | 5 | 5 |
| R21 | 5 | 5 | 5 | 5 |


## o-tier

Người tổ chức: Tier và điều chỉnh đội. Các dòng: R05, R10, R15, R18, R19, R21.


| Dòng | O_C6 | O_C7 | O_C9 |
| --- | --- | --- | --- |
| R05 | 3 | 3 | 5 |
| R10 | 2 | 3 | 2 |
| R15 | 4 | 5 | 4 |
| R18 | 1 | 4 | 4 |
| R19 | 5 | 5 | 3 |
| R21 | 5 | 5 | 5 |


## o-payment

Người tổ chức: công việc sau trận. Các dòng: R05, R10, R15, R18, R19, R21.


| Dòng | O_D10A | O_D10B | O_D10C | O_D10D |
| --- | --- | --- | --- | --- |
| R05 | 5 | 5 | 4 | 5–10 phút |
| R10 | 3 | 3 | 4 | 5–10 phút |
| R15 | 5 | 5 | 5 | 11–20 phút |
| R18 | 5 | 5 | 4 | 11–20 phút |
| R19 | 5 | 2 | 5 | 11–20 phút |
| R21 | 5 | 5 | 5 | Trên 20 phút |


## payment-and-features

Minh bạch, QR và lựa chọn tính năng của 16 phản hồi thuộc hai vai trò mục tiêu.


| Dòng | Vai trò | U_E11 | U_E12 | U_F13 | Số chọn | Vượt 3 |
| --- | --- | --- | --- | --- | --- | --- |
| R01 | P | 5 | 5 | A, B, C | 3 | Không |
| R02 | P | 3 | 2 | A | 1 | Không |
| R05 | O | 4 | 5 | A, D, G, H, I | 5 | Có |
| R09 | P | 4 | 4 | A, E, G, H | 4 | Có |
| R10 | O | 3 | 3 | A, B, C, I, J | 5 | Có |
| R11 | P | 5 | 5 | A, D, E, H, J | 5 | Có |
| R14 | P | 5 | 4 | C, G, H, J | 4 | Có |
| R15 | O | 4 | 4 | A, G, I | 3 | Không |
| R16 | P | 5 | 5 | A, F, G | 3 | Không |
| R17 | P | 5 | 5 | A, D, G, H | 4 | Có |
| R18 | O | 5 | 5 | D, G, I | 3 | Không |
| R19 | O | 5 | 5 | A, D, E, F, G, H, I, J | 8 | Có |
| R20 | P | 5 | 5 | A, B, C, D, E, F, G, H, I, J | 10 | Có |
| R21 | O | 5 | 5 | A, B, C, D, E, F, G, H, I, J | 10 | Có |
| R22 | P | 5 | 5 | A, B, D | 3 | Không |
| R23 | P | 1 | 1 | A, B, C | 3 | Không |


Mã lựa chọn của U_F13:


| Mã | Lựa chọn nguyên văn |
| --- | --- |
| A | Thông báo khi có trận mới / nhắc chưa vote |
| B | Vote tham gia trận nhanh |
| C | Xem lịch và thông tin trận sắp tới |
| D | Điểm danh người có mặt tại sân |
| E | Chia đội tự động theo cấp độ thành viên |
| F | Xem kết quả và độ cân bằng của hai đội |
| G | Tự động tính và chia tiền sân |
| H | Tạo QR thanh toán |
| I | Theo dõi ai đã trả / chưa trả |
| J | Widget màn hình chính hiển thị trận sắp tới |


Có **9/16** phản hồi chọn quá ba tính năng. **14/16** chọn A (thông báo); trong bảy phản hồi tuân thủ, **6/7** chọn A. Đây là số lượt chọn và phân tích bổ sung, không phải thứ hạng “top 3” hợp lệ hoặc bằng chứng hiệu quả thông báo.



## concept

Bảy phản hồi không chơi bóng chỉ dùng đánh giá concept, không gộp vào nhóm mục tiêu.


| Dòng | C_A1 | C_A2 | C_A3 | C_A4 | C_A5 | C_A6 | C_A7 | C_A8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R03 | 5 | 4 | 4 | 4 | 4 | 4 | 5 | 4 |
| R04 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 3 |
| R06 | 3 | 4 | 3 | 5 | 5 | 4 | 5 | 3 |
| R07 | 4 | 3 | 4 | 3 | 4 | 3 | 4 | 3 |
| R08 | 3 | 3 | 5 | 4 | 4 | 3 | 3 | 4 |
| R12 | 4 | 2 | 3 | 4 | 2 | 3 | 4 | 3 |
| R13 | 3 | 2 | 5 | 3 | 2 | 3 | 4 | 3 |


## Những dữ liệu không công khai trong bản trích

Timestamp từng dòng (A), câu mở của nhóm mục tiêu (W), câu mở của nhóm concept (AH) và nội dung tự nhập ở lựa chọn Khác không được xuất. Câu concept nhiều lựa chọn ở AG không dùng cho E1–E7 nên không đưa vào bản trích này. Cột X là câu concept trùng tiêu đề và trống cả 23 dòng; dùng Y cho C_A1. Các chủ đề mở trong Research là tổng hợp của nhóm, không có bản trả lời nguyên văn công khai để đối chiếu từng dòng.
