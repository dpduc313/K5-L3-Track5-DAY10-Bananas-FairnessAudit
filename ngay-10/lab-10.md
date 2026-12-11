# Ghi chép Lab 10

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Sau giảm thiểu, độ chính xác đổi bao nhiêu, và vì sao “độ chính xác” ở đây không phải một thước đo trung lập: Độ chính xác giảm từ 0.708 ở v1 xuống 0.692 ở v2. Chỉ số này đo mức độ mô hình khớp với quyết định cũ của nhân viên tuyển dụng. Nếu quy trình cũ có thiên lệch, mô hình có thể đạt độ chính xác cao bằng cách lặp lại thiên lệch đó.
- Chỉ số nào vẫn còn chênh sau giảm thiểu, và nhóm đề nghị sửa gì ở dữ liệu hay quy trình: Chênh EO theo giới tính giảm từ 0.13 xuống 0.12, với TPR v2 là 0.62 ở Nữ (n=122) và 0.74 ở Nam (n=855). Chênh PP theo khu vực tăng từ 0.01 lên 0.21, còn theo giới tính tăng từ 0.10 lên 0.14. Báo cáo kiểm định đề nghị xác minh số năm kinh nghiệm bằng giấy tờ và xây dựng nhãn mới từ kết quả ba tháng lái thử.
- Nhóm từ 50 tuổi chỉ có 40 người: nhóm kết luận được gì, không kết luận được gì: Trong bộ hồ sơ này, DI theo tuổi tăng từ 0.78 lên 0.95 nhưng chênh EO tăng từ 0.03 lên 0.16. Ở v2, nhóm từ 50 tuổi (n=40) có tỷ lệ duyệt 0.53 và TPR 0.88, còn nhóm dưới 50 tuổi (n=937) có tỷ lệ duyệt 0.55 và TPR 0.72. Kết quả mô tả mẫu hiện có, với nhóm từ 50 tuổi quá nhỏ để kết luận chênh lệch sẽ ổn định ở các đợt tuyển dụng khác.

## Nguồn đã kiểm lại

- Độ chính xác và các số DI, EO, PP, TPR, tỷ lệ duyệt và cỡ nhóm được đối chiếu với [bảng v1](../ket-qua/v1-cong-bang.md) và [bảng v2](../ket-qua/v2-cong-bang.md).
- Cách đọc các chỉ số và tác động của thiên lệch nhãn được đối chiếu với [bản tóm tắt của lab](../du-lieu/tom-tat-cong-bang-giai-thich.md). Các đề xuất về kinh nghiệm và nhãn lấy từ [báo cáo kiểm định, mục 5](kiem-dinh.md).
- Ticket #2 ghi nhận việc dùng Claude Code để gợi ý cho Phần A. Trong lượt cập nhật này, Codex chạy lại các lệnh Phần A, đối chiếu kết quả và soạn phần ghi chép cùng model card.
- Lượt rà soát cuối trước khi nộp Checkpoint 2 (`#10`, `@vinhnk2753-blip`): chạy lại toàn bộ 5 script Phần B (`giao_thoa.py`, `rashomon.py`, `khieu_nai.py`, `thieu_nhan_khau.py`, `kiem_dinh_llm.py`) xác nhận 7/7 tệp JSON trong `ket-qua/` tái lập khớp 100%, đồng bộ phân loại rủi ro A10 trên `model-card.md` và `checkpoint-2.md`, hoàn thiện `TEAM.md` và soát lại bằng `python -m labkit --checkpoint-2` (có hỗ trợ rà soát của trợ lý AI, mọi con số đã đối chiếu trực tiếp với `ket-qua/`).

## Phần B (40 điểm)

Xong Phần A, chuyển sang [`lab-10-phan-b/README.md`](lab-10-phan-b/README.md): thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo "đẹp", kiểm định LLM lọc CV. Trả lời vào [`lab-10-phan-b/tra-loi.md`](lab-10-phan-b/tra-loi.md). Nộp cùng hạn Checkpoint 2.
