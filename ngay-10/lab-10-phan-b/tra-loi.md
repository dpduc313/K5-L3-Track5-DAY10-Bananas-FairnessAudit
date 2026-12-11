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

- Số mô hình trong tập Rashomon: …
- Số hồ sơ bị lật: …
- Dải DI giới trong tập: …
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": …

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: …
- Số điểm trung bình nhóm đó phải thêm: …
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: …

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.82.
- Cận trên DI: 1.00.
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: DI 0.94 chỉ tính trên phần có giới tính đã biết, trong khi 147 hồ sơ bị ẩn và bài mô phỏng chỉ cho biết tổng cộng có 15 hồ sơ nữ bị ẩn. Báo khoảng [0.82, 1.00] cùng giả định về tổng số này để phản ánh các cách phân bổ có thể có, không suy giới tính từng hồ sơ từ tên.

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): …
- Lý do ngắn cho từng đoạn: …

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: …
- Số CV bị lật khi đổi danh tính: …
- Số CV bị lật khi chỉ gọi lại: …
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): …
- Kết luận cho ứng viên và cho CaseCo: …
