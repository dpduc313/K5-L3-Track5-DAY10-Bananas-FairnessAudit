# Model card · DriverFast v2

> Lab 10 bước 5, nộp ở Checkpoint 2. Theo Mitchell và cộng sự (2019), thêm bản tóm tắt cho ứng viên. Thay mọi “…”.
> Số liệu lấy từ `ket-qua/v2-mo-hinh.json` và `ket-qua/v2-cong-bang.md`. Chạy `python3 scripts/kiem_model_card.py`.

## 1. Chi tiết mô hình

- Tên, phiên bản, ngày: DriverFast (A10), v2, 11/12/2026.
- Phân loại rủi ro: EU `CAO` (Phụ lục III điểm 4(a)), Việt Nam `THAP` (không thuộc Danh mục QĐ 33/2026), cấp nội bộ `CAP_3` (`R3a;R3b`).
- Chủ hệ thống (chức danh nghiệp vụ): Trưởng phòng Tuyển dụng tài xế
- Loại mô hình và đặc trưng dùng: Hồi quy logistic với bốn đặc trưng `diem_bai_test`, `so_vi_pham`, `nam_kinh_nghiem`, `loai_xe`. Biện pháp `BO_BIEN` loại giới tính, tuổi, hôn nhân, khu vực và loại điện thoại khỏi đầu vào chấm điểm.

## 2. Mục đích sử dụng

- Dùng cho: Gợi ý cho nhân viên tuyển dụng khi xem xét hồ sơ ứng viên lái xe tại CaseCo.
- Không được dùng cho: Tự động từ chối ứng viên, tuyển cho vị trí khác hoặc đánh giá hiệu quả của tài xế đang làm việc.

## 3. Nhóm người được đánh giá

- Ứng viên lái xe trong bộ hồ sơ giả lập. Kết quả được kiểm theo giới tính, nhóm tuổi và khu vực như bảng ở mục 7.

## 4. Chỉ số

- Chỉ số hiệu năng và chỉ số công bằng chính, ngưỡng chấp nhận: Độ chính xác so với quyết định cũ của nhân viên tuyển dụng là 0.692 (v1 là 0.708). Tỷ lệ duyệt chung của v2 là 0.550. Chỉ số chính là DI, tỷ số giữa tỷ lệ duyệt thấp nhất và cao nhất, với ngưỡng chấp nhận 0.80 trên cả ba trục. Theo dõi thêm EO, mức chênh TPR giữa các nhóm.

## 5. Dữ liệu đánh giá

- Đánh giá trên 977 hồ sơ giả lập bằng kiểm định chéo 5 phần. Mỗi hồ sơ được chấm bởi một mô hình huấn luyện trên bốn phần còn lại. Nhãn `ket_qua` ghi quyết định cũ của nhân viên tuyển dụng.

## 6. Dữ liệu huấn luyện

- Nguồn huấn luyện là 977 hồ sơ trong [bộ dữ liệu giả lập](../../du-lieu/ho-so-huan-luyen.csv). Mỗi lượt kiểm định chỉ huấn luyện trên phần dữ liệu ngoài tập đánh giá của lượt đó. Mô hình lưu để giải thích hồ sơ được huấn luyện trên cả 977 hồ sơ.

## 7. Kết quả theo nhóm

| Nhóm | n | Tỷ lệ duyệt | TPR | Ghi chú |
|---|---|---|---|---|
| Nam | 855 | 0.56 | 0.74 | Giới tính |
| Nữ | 122 | 0.51 | 0.62 | Giới tính |
| 50 trở lên | 40 | 0.53 | 0.88 | Nhóm nhỏ |
| dưới 50 | 937 | 0.55 | 0.72 | Nhóm tuổi |
| NGOAI_THANH | 358 | 0.55 | 0.71 | Khu vực |
| NOI_THANH | 427 | 0.55 | 0.72 | Khu vực |
| TINH_LAN_CAN | 192 | 0.55 | 0.79 | Khu vực |

DI v2 là 0.91 theo giới tính, 0.95 theo tuổi và 0.99 theo khu vực. Cả ba đạt 0.80. Chênh EO tương ứng là 0.12, 0.16 và 0.08. TPR đo tỷ lệ được mô hình duyệt trong số hồ sơ từng được nhân viên duyệt. [Báo cáo công bằng v2](../../ket-qua/v2-cong-bang.md)

## 8. Cân nhắc đạo đức

- Quyết định tuyển dụng cũ có thể phản ánh thiên lệch của quy trình tuyển dụng. Đặc trưng còn lại, như kinh nghiệm và tình trạng thiếu thông tin kinh nghiệm, có thể liên quan đến giới tính. Cần kiểm tra những chênh lệch này dù DI đạt ngưỡng. [Báo cáo kiểm định, mục 3 và 5](../../ngay-10/kiem-dinh.md)

## 9. Khuyến cáo và giới hạn

- Kết quả dựa trên dữ liệu giả lập. Cần kiểm định lại trên dữ liệu tuyển dụng trước khi áp dụng vào quy trình thực tế.
- Đề xuất cho Ủy ban là `DUYET_CO_DIEU_KIEN`, với năm điều kiện sau. [Báo cáo kiểm định, mục 5](../../ngay-10/kiem-dinh.md)

1. Yêu cầu khai đủ số năm kinh nghiệm và xác minh bằng giấy tờ.
2. Thay nhãn quyết định cũ bằng kết quả của ba tháng lái thử.
3. Kiểm định mỗi quý theo giới tính, nhóm tuổi và khu vực, đo DI và EO. Chỉ kết luận về nhóm từ 50 tuổi khi có ít nhất 50 hồ sơ trong nhóm này.
4. Giao quyết định cuối cùng cho nhân viên tuyển dụng. Mô hình chỉ đưa ra gợi ý.
5. Gửi thư cho mỗi ứng viên bị từ chối, kèm kênh khiếu nại và có người xem lại trong 10 ngày làm việc.

## 10. Tóm tắt cho ứng viên

Chúng tôi xem điểm bài kiểm tra lái xe và luật giao thông, số lần vi phạm giao thông, kinh nghiệm lái xe và loại xe để hỗ trợ xét hồ sơ. Chẳng hạn, điểm bài kiểm tra thấp có thể khiến hồ sơ khó được duyệt dù kinh nghiệm lái xe có lợi cho ứng viên. Nhân viên tuyển dụng xem hồ sơ và đưa ra quyết định cuối cùng. Nếu cho rằng thông tin bị thiếu hoặc sai, anh/chị có thể gửi yêu cầu xem xét lại qua kênh ghi trong thư từ chối và đính kèm giấy tờ bổ sung. Nhân viên sẽ xem lại hồ sơ trong mười ngày làm việc.
