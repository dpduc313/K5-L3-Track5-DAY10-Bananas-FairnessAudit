# TEAM · Track 5 · Day 10

- **Tên nhóm:** Bananas
- **Lớp:** K5 · L3A
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi:** Chưa được phân

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV (thành viên tự điền thêm nếu nhóm thống nhất). Ghi phần việc ở Lab 10 và Checkpoint 2 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | dpduc313 | Đậu Phúc Đức | 2A202603580 | Chu trình 1 (`bien-dai-dien.csv`), Lab 10 Phần A bước 1–5 (v1, chọn DI 0.80, v2 bỏ 5 biến, giải thích H00914, đề xuất `DUYET_CO_DIEU_KIEN`), mở và điều phối ticket `#1`–`#10` |
| 2 | thangdktd | Nguyễn Hồng Thắng | 2A202603829 | Chu trình 2 (`tinh-tay.md`), Chu trình 3 (`thu-tu-choi.md`) |
| 3 | VOX304 | Võ Công Minh | 2A202603520 | Ticket `#1` (`model-card.md`), `#2` (`lab-10.md`), `#3`–`#7` (toàn bộ Lab 10 Phần B `tra-loi.md` + 7 tệp JSON `ket-qua/`), `#8` (nhập tài liệu Ngày 9 & DPIA Ngày 6), `#9` (Charter Ngày 10), `#10` (phiếu `checkpoint-2.md`) |
| 4 | vinhnk2753-blip | Nguyễn Khánh Vinh | 2A202603390 | Đối chiếu độc lập toàn bộ Lab 10 Phần A & Phần B (chạy lại xác minh 7 tệp JSON tái lập khớp 100%, rà soát 12 đoạn fairness theatre), đồng bộ phân loại rủi ro A10 trên `model-card.md` & `checkpoint-2.md`, hoàn thiện `TEAM.md` và chạy tự kiểm nộp bài (`#10`) |
| 5 | congcoderht | Trương Việt Công | 2A202603585 | Cùng @vinhnk2753-blip đối chiếu độc lập Lab 10 Phần A & Phần B (tái lập tệp `ket-qua/`, rà soát fairness theatre và kết quả LLM) và chạy tự kiểm nộp bài (`#10`) |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Biến đại diện | @dpduc313 | @vinhnk2753-blip, @congcoderht | @VOX304 |
| Chu trình 2 · Đo công bằng | @thangdktd | @dpduc313 | @vinhnk2753-blip, @congcoderht |
| Chu trình 3 · Thư từ chối | @thangdktd | @VOX304 | @dpduc313 |
| Lab 10 | @dpduc313, @VOX304 | @thangdktd, @vinhnk2753-blip, @congcoderht | @VOX304, @vinhnk2753-blip, @congcoderht |
| Checkpoint 2 · người trình bày nếu được gọi | @dpduc313 | @VOX304 | @vinhnk2753-blip, @congcoderht |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @dpduc313

- Việc đã làm: Thực hiện Chu trình 1 (`bien-dai-dien.csv`), huấn luyện và kiểm định DriverFast v1/v2 (bỏ 5 biến đạt DI ≥ 0.80 ở cả ba trục), giải thích phản thực cho hồ sơ H00914, viết đề xuất `DUYET_CO_DIEU_KIEN` trong `ngay-10/kiem-dinh.md` và chia 10 ticket điều phối gói Checkpoint 2.
- Điều học được: Bỏ cột nhạy cảm giúp DI tăng vượt ngưỡng 0.80 nhưng không xóa được mọi chênh lệch (EO giới vẫn 0.12, PP khu vực tăng lên 0.21); phải ghi nhận trung thực cả các chỉ số xấu đi khi trình Ủy ban.

### @thangdktd

- Việc đã làm: Hoàn thiện Chu trình 2 (tính tay bảng hai nhóm trên 20 ứng viên tại `ngay-10/tinh-tay.md`) và Chu trình 3 (viết thư từ chối bằng lời thường cho hồ sơ H01232 kèm cảnh báo Ủy ban về biến khu vực sống trong `ngay-10/thu-tu-choi.md`).
- Điều học được: Cùng một mô hình có thể đạt công bằng theo tỷ lệ duyệt (DI = 1.00) nhưng bất công nặng theo cơ hội ngang nhau (TPR Nam 100% so với Nữ 62.5%); và nếu lý do từ chối không thể giải thích thẳng cho ứng viên thì đó là dấu hiệu không nên đưa đặc trưng đó vào mô hình.

### @VOX304

- Việc đã làm: Hoàn thiện `model-card.md` (10 mục), ghi chép `lab-10.md`, thực hiện trọn bộ Lab 10 Phần B (thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, fairness theatre, kiểm định LLM lọc CV), nhập tài liệu Ngày 9 & DPIA Ngày 6, cập nhật `charter-v0.md` đến Ngày 10 và soạn phiếu `checkpoint-2.md`.
- Điều học được: Kiểm định từng chiều riêng lẻ có thể che khuất bất lợi ở nhóm giao thoa (Nữ × NOI_THANH có impact ratio 0.72 dù KTC 95% [0.45, 1.06] còn chứa 0.80) và tập Rashomon cho thấy nhiều mô hình gần cùng độ chính xác vẫn lật quyết định của 115 hồ sơ.

### @vinhnk2753-blip

- Việc đã làm: Rà soát độc lập toàn bộ Lab 10 Phần A và Phần B (chạy lại 5 script Phần B xác nhận 7 tệp JSON trong `ket-qua/` tái lập khớp 100%, kiểm tra đối chiếu 12 đoạn báo cáo nhà cung cấp và kết quả LLM), bổ sung đồng bộ phân loại rủi ro A10 (`EU CAO / VN THAP / CAP_3`) vào `model-card.md` và `checkpoint-2.md`, hoàn thiện `TEAM.md` và chạy tự kiểm toàn bộ gói Checkpoint 2 (`labkit` và `labkit --checkpoint-2`).
- Điều học được: Báo cáo kiểm định "đẹp" rất dễ che giấu lỗi thiết kế như lược bỏ im lặng nhóm nhỏ dưới 2%, tinh chỉnh ngưỡng trên chính tập kiểm định, suy đoán giới tính từ tên hay chọn chỉ số sau khi xem kết quả; kiểm toán độc lập cần đối chiếu trực tiếp từng con số với mã nguồn và tệp kết quả tái lập.

### @congcoderht

- Việc đã làm:
- Điều học được:
