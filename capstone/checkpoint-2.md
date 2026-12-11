# Checkpoint 2 · Khung quản trị AI v1 · Nhóm Bananas

> Phiếu tự kiểm trước khi nộp Checkpoint 2 (25% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng (trong fork này, hoặc ghi rõ fork Ngày nào)
> và một câu nhóm tự đánh giá. Không còn ô “…” trước khi chạy `python3 -m labkit --checkpoint-2`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Danh mục AI (Ngày 7) | capstone/khung-ai/danh-muc-ai.csv | Danh mục xác định mục đích hỗ trợ tuyển dụng của A10 và giao quyết định cuối cho nhân viên tuyển dụng. |
| Xếp loại rủi ro theo hai luật (Ngày 8) | capstone/khung-ai/xep-loai-rui-ro.csv | Bảng ghi hai mức riêng cho A10, EU `CAO` và Việt Nam `THAP`, cùng nghĩa vụ và người phụ trách tuân thủ. |
| Sổ đăng ký AI và chính sách AI (Ngày 9) | capstone/khung-ai/so-dang-ky-ai.csv, capstone/khung-ai/chinh-sach-ai.md | Sổ ghi A10 ở cấp `CAP_3`, lần kiểm định gần nhất `2026-12` và cấp phê duyệt, có thể đối chiếu với quy trình trong chính sách. |
| DPIA (Ngày 6) | capstone/dpia-nhap.md | Bản nháp ghi luồng dữ liệu và biện pháp bảo vệ cho tính năng Gợi ý điểm đến. |
| Đánh giá tác động AI (Ngày 9) | capstone/khung-ai/danh-gia-tac-dong.md | Đánh giá A08 SafeScore xác định tác hại, biện pháp và người chịu trách nhiệm, đồng thời dẫn tới DPIA FaceCheck và SafeScore. |
| Kiểm định công bằng (Ngày 10) | ngay-10/kiem-dinh.md | DriverFast v2 đạt DI 0.80 trở lên trên ba trục, vẫn cần theo dõi EO và thực hiện các điều kiện trước khi triển khai. |
| Model card (Ngày 10) | capstone/khung-ai/model-card.md | Model card nêu kết quả theo nhóm, ghi cỡ mẫu nhỏ và hướng dẫn ứng viên yêu cầu người xem lại quyết định. |

## Soát chéo DriverFast (A10)

Cùng một hệ thống phải mang cùng thông tin ở mọi nơi. Ghi giá trị nhóm dùng ở từng file; cột cuối là `CO` hoặc `KHONG`.

| Thông tin | danh-muc-ai.csv | xep-loai-rui-ro.csv | so-dang-ky-ai.csv | danh-gia-tac-dong.md | model-card.md | Khớp? |
|---|---|---|---|---|---|---|
| Chủ hệ thống | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế (phụ trách tuân thủ) | Trưởng phòng Tuyển dụng tài xế | Đánh giá A08, thiếu trường chủ hệ thống A10 | Trưởng phòng Tuyển dụng tài xế | CO |
| Mức rủi ro (bậc EU, mức Việt Nam, cấp nội bộ) | Tác động `CAO` trong danh mục | EU `CAO`, Việt Nam `THAP` | EU `CAO`, Việt Nam `THAP`, `CAP_3` | Đánh giá A08, thiếu phân loại A10 | EU `CAO`, Việt Nam `THAP`, `CAP_3` (mục 1) | CO |
| Tác hại hay chỉ số công bằng chính | Ứng viên tài xế chịu ảnh hưởng từ đề xuất duyệt hoặc từ chối | Có nghĩa vụ quản trị rủi ro và giám sát con người, thiếu chỉ số công bằng chính | Đề xuất duyệt hay từ chối hồ sơ, thiếu chỉ số công bằng chính | Tác hại được đánh giá cho A08 SafeScore | DI ≥ 0.80 trên ba trục, theo dõi EO | KHONG |

Hai dòng `CO` xác nhận các giá trị A10 có thể đối chiếu khớp nhau.

## Điểm yếu nhất nhóm tự thấy

Nhãn huấn luyện vẫn là quyết định cũ của nhân viên tuyển dụng. EO và PP vì thế đo so với một chuẩn có thể đã thiên lệch. Nhóm từ 50 tuổi trở lên chỉ có n=40, nên cần thêm hồ sơ trước khi kết luận chênh lệch theo tuổi ổn định.

Dòng `KHONG` trong bảng soát chéo là khoảng trống thật, nhóm chưa sửa kịp: tác hại và chỉ số công bằng chính của A10 chỉ có trong model card (DI ≥ 0.80 trên ba trục, theo dõi EO) và `ngay-10/kiem-dinh.md`. `so-dang-ky-ai.csv` và `xep-loai-rui-ro.csv` chưa ghi chỉ số này. Đánh giá tác động Ngày 9 làm cho A08 SafeScore nên chưa có tác hại của A10. Trước khi Ủy ban duyệt v2, Trưởng phòng Tuyển dụng tài xế cần lập đánh giá tác động riêng cho A10 và thêm chỉ số DI ngưỡng 0.80 vào sổ đăng ký, để ba nơi mang cùng một thông tin.
