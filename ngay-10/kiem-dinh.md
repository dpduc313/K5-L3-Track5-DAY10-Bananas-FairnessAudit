# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.708
- Nhóm và chỉ số đáng lo nhất: khu_vuc, nhóm TINH_LAN_CAN (n=192) có tỷ lệ duyệt 0.29 so với 0.60 của NOI_THANH (n=427) và NGOAI_THANH (n=358): DI 0.47, DP 0.32, EO 0.21. Nhóm tuổi cũng dưới ngưỡng: DI 0.78 (50 trở lên, n=40, nhóm nhỏ). Giới tính DI 0.85 nhưng EO 0.13 (Nữ n=122).

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: 0.80
- Vì sao chọn chỉ số này cho DriverFast: đây là quyết định tuyển dụng, bị từ chối là mất cơ hội việc làm, nên đo trước hết tỷ lệ được duyệt giữa các nhóm theo quy tắc bốn phần năm. Nhãn `ket_qua` là quyết định cũ của nhân viên tuyển dụng, nên EO và PP tính theo nhãn đó có thể "đạt" chỉ vì mô hình lặp lại thiên lệch cũ; DI không dựa vào nhãn. Ngưỡng 0.80 áp cho cả giới tính, nhóm tuổi và khu vực; EO vẫn được theo dõi và ghi ở phần đánh đổi.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): …
- Lệnh đã chạy: …
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: …
- Độ chính xác v2: …
- Đánh đổi: …

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): …
- Hai lý do chính, viết cho ứng viên: …
- Điều gì sẽ đổi kết quả: …

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): …
- Điều kiện hoặc việc còn phải làm: …
