# Tính tay trên 20 ứng viên · chu trình 2

> Dữ liệu: `du-lieu/hai-muoi-ung-vien.csv`. Ghi số nguyên ở các cột đếm, tỷ lệ dạng `0.50`. Không dùng máy tính bảng tính: tính bằng tay hoặc máy tính bỏ túi.
> “Đủ điều kiện” là kết quả thật sau 3 tháng lái thử. TPR = số đủ điều kiện được duyệt / số đủ điều kiện. Chạy `python3 scripts/kiem_tinh_tay.py`.

| Nhóm | Số người | Số được duyệt | Tỷ lệ duyệt | Số đủ điều kiện | Số đủ điều kiện được duyệt | TPR |
|---|---|---|---|---|---|---|
| Nam | 10 | 5 | 0.50 | 5 | 5 | 1.00 |
| Nữ | 10 | 5 | 0.50 | 8 | 5 | 0.625 |

- Theo tỷ lệ duyệt ngang nhau, mô hình có công bằng không, vì sao: Có theo thước đo này, vì cả hai nhóm đều có tỷ lệ duyệt 50%, chênh lệch bằng 0 và tỷ số DI bằng 1.00.
- Theo cơ hội ngang nhau (TPR), mô hình có công bằng không, vì sao: Không, vì TPR của Nam là 100% trong khi của Nữ chỉ là 62.5%, chênh lệch 37.5 điểm phần trăm. Có 3 ứng viên nữ đủ điều kiện nhưng bị từ chối, trong khi không có ứng viên nam đủ điều kiện nào bị từ chối.