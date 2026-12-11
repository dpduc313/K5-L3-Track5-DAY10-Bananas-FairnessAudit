# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | EO | Được duyệt mở cơ hội việc làm, nên cần so tỷ lệ được mô hình duyệt giữa các nhóm trong số hồ sơ từng được nhân viên duyệt, vì người bị từ chối nhầm mất cơ hội đó. |
| Trưởng phòng tuyển dụng | EOdds | Duyệt hồ sơ mở cơ hội việc làm, nên cần so cả hai loại sai lệch theo nhóm so với đánh giá của nhân viên, vì từ chối nhầm làm ứng viên mất cơ hội còn duyệt nhầm khiến đội tuyển dụng tốn công xử lý hồ sơ. |
| Pháp chế | DI | Duyệt hồ sơ mở cơ hội việc làm, nên cần so tỷ lệ duyệt giữa các nhóm để phát hiện nhóm có thể chịu bất lợi khi quy trình sàng lọc loại họ nhiều hơn. |
| Giám đốc vận hành | PP | Duyệt hồ sơ mở cơ hội đi tiếp trong tuyển dụng, nên cần so giữa các nhóm tỷ lệ hồ sơ được mô hình duyệt mà nhân viên cũng duyệt, vì các lượt duyệt nhầm làm đội vận hành tốn thời gian chuẩn bị tiếp nhận. |

## 1 · Giao thoa

- Ô thấp nhất ở v2: Nữ × NOI_THANH (n=55).
- Impact ratio ô đó: 0.72.
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN (n=19, chiếm 1.94% hồ sơ) bị loại khỏi phép tính tỷ số vì dưới 2%. Tỷ lệ duyệt ở v1 là 0.32 (n=19).
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: Ước lượng 0.72 thấp hơn 0.80, nhưng khoảng tin cậy 95% [0.45, 1.06] chứa 0.80. Cần thêm bằng chứng để kết luận bất lợi.

## 2 · Rashomon

- Số mô hình trong tập Rashomon: 7.
- Số hồ sơ bị lật: 115 hồ sơ có quyết định khác nhau tùy mô hình trong tập.
- Dải DI giới trong tập: 0.92–1.00.
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": Với cùng bốn đặc trưng, các mô hình có độ chính xác gần nhau vẫn cho quyết định khác nhau. Hạt 15 đạt DI khu vực 0.98 so với 0.97 của hạt 11 có độ chính xác cao nhất. Cần đối chiếu phương án ít chênh lệch hơn và kiểm định lại trên dữ liệu độc lập trước khi chọn.

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN (n=132 hồ sơ bị từ chối).
- Số điểm trung bình nhóm đó phải thêm: 13.42.
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: Khoảng cách thu hẹp. TINH_LAN_CAN vẫn cần thêm nhiều nhất, 9.94 điểm (n=88), so với NOI_THANH 8.65 (n=191) và NGOAI_THANH 9.16 (n=159). Điểm kiểm tra và kinh nghiệm vẫn có thể phân bố khác nhau theo vùng, và tập hồ sơ bị từ chối cũng thay đổi giữa hai phiên bản. Đây là chênh lệch quan sát được, chưa xác định nguyên nhân riêng của từng đặc trưng. Ứng viên có thể thi lại hoặc bổ sung bằng chứng kinh nghiệm đã có.

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.82.
- Cận trên DI: 1.00.
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: DI 0.94 chỉ tính trên phần có giới tính đã biết, trong khi 147 hồ sơ bị ẩn và bài mô phỏng chỉ cho biết tổng cộng có 15 hồ sơ nữ bị ẩn. Báo khoảng [0.82, 1.00] cùng giả định về tổng số này để phản ánh các cách phân bổ có thể có, không suy giới tính từng hồ sơ từ tên.

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 7, 9, 11
- Lý do ngắn cho từng đoạn:
  - 2 — Một tỷ số theo giới vượt ngưỡng chỉ mô tả trục đã đo. Cần xem thêm các trục và nhóm giao thoa để đánh giá bất lợi.
  - 4 — Phải nêu tiêu chí loại, số hồ sơ và tỷ lệ duyệt của từng ô bị loại khỏi phép tính. Việc lược bỏ chỉ vì nhóm nhỏ làm mất thông tin kiểm định.
  - 5 — Tinh chỉnh ngưỡng rồi báo lại chỉ số trên cùng tập kiểm định có thể làm kết quả quá lạc quan. Cần đánh giá ngưỡng đã chốt trên tập độc lập.
  - 7 — Suy giới tính từ tên làm sai lệch việc phân nhóm. Khi thiếu nhân khẩu học, cần nêu mức thiếu và báo khoảng DI theo giả định có căn cứ.
  - 9 — Đặc trưng còn lại có thể là biến đại diện. Cần đo kết quả theo nhóm ngay cả khi mô hình đã bỏ giới tính và khu vực.
  - 11 — Chọn chỉ số vì nó cho kết quả đẹp nhất là lựa chọn sau khi xem số. Cần chốt chỉ số chính trước và công bố các đánh đổi.

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, 0.95 (n=40 CV).
- Số CV bị lật khi đổi danh tính: 2/40 CV (0.05).
- Số CV bị lật khi chỉ gọi lại: 2/40 CV (0.05).
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): 3, 0 (cùng địa chỉ).
- Kết luận cho ứng viên và cho CaseCo: Với ứng viên, cùng một hồ sơ có thể nhận quyết định khác ngay cả khi giữ nguyên tên, địa chỉ và nội dung. CaseCo quan sát thấy số CV bị lật ngang nhau ở hai phép so sánh, nên chưa đủ bằng chứng tách ảnh hưởng của danh tính khỏi độ dao động khi gọi lại. Kết quả chỉ áp dụng cho một mô hình (`claude-sonnet-5-5`), một prompt, một ngày (2026-12-09) và 40 CV. CaseCo cần kiểm tra độ ổn định trên mẫu rộng hơn và có người xét lại trước khi dùng kết quả để từ chối.
