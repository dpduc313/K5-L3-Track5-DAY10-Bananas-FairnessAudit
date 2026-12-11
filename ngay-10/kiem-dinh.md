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

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN
- Lệnh đã chạy: `python3 scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt` rồi `python3 scripts/do_cong_bang.py --ten v2 --so-sanh v1` (bỏ gioi_tinh, tuoi, hon_nhan, khu_vuc, thiet_bi; giữ diem_bai_test, so_vi_pham, nam_kinh_nghiem, loai_xe)
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: DI gioi_tinh 0.85 → 0.91 (Nam n=855, Nữ n=122); DI nhom_tuoi 0.78 → 0.95 (50 trở lên n=40, dưới 50 n=937); DI khu_vuc 0.47 → 0.99 (TINH_LAN_CAN n=192, NOI_THANH n=427, NGOAI_THANH n=358). Cả ba đạt ngưỡng 0.80.
- Độ chính xác v2: 0.692
- Đánh đổi: độ chính xác giảm 0.708 → 0.692 so với quyết định cũ của nhân viên. Ba chỉ số xấu đi: EO nhom_tuoi 0.03 → 0.16 (nhóm 50 trở lên chỉ n=40, kết luận dè dặt); PP khu_vuc 0.01 → 0.21 (PPV TINH_LAN_CAN 0.54 so với 0.75 NOI_THANH: trong số người tỉnh lân cận được duyệt, ít người hơn từng được nhân viên duyệt); PP gioi_tinh 0.10 → 0.14 (PPV Nữ 0.58, Nam 0.72). EO gioi_tinh gần như không đổi 0.13 → 0.12 (TPR Nữ 0.62, Nam 0.74), vẫn chênh hơn 10 điểm dù đã bỏ cột giới tính, có thể qua nam_kinh_nghiem (Cramér's V với giới tính 0.30).

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H00914
- Hai lý do chính, viết cho ứng viên: (1) Điểm bài kiểm tra lái xe và luật giao thông của anh/chị chưa đạt mức mà các hồ sơ được duyệt thường có. (2) Số năm kinh nghiệm anh/chị khai giúp hồ sơ, nhưng chưa đủ bù cho điểm bài kiểm tra.
- Điều gì sẽ đổi kết quả: Anh/chị có thể thi lại bài kiểm tra và đạt thêm khoảng 3 điểm. Nếu anh/chị có thêm kinh nghiệm lái xe chưa khai (khoảng 2 năm), hãy bổ sung giấy tờ chứng minh. Một trong hai việc này đủ để hồ sơ được duyệt.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): DUYET_CO_DIEU_KIEN
- Điều kiện hoặc việc còn phải làm: (1) dữ liệu kinh nghiệm: bắt buộc khai nam_kinh_nghiem và kiểm chứng bằng giấy tờ, không để trống, vì ô trống là nguồn chênh theo giới tính (EO giới v2 0.12); (2) nhãn: làm nhãn mới từ kết quả 3 tháng lái thử thay cho quyết định cũ của nhân viên tuyển dụng; (3) kiểm định lại mỗi quý theo giới tính, nhóm tuổi, khu vực, đo cả DI và EO; nhóm 50 trở lên (n=40) chỉ kết luận khi đủ 50 người; (4) người quyết định cuối là nhân viên tuyển dụng, mô hình chỉ đề xuất, không tự động từ chối; (5) khiếu nại: mỗi hồ sơ bị từ chối nhận thư từ chối kèm kênh khiếu nại có người xem lại trong 10 ngày làm việc. Chủ hệ thống chịu trách nhiệm: Trưởng phòng Tuyển dụng tài xế.
