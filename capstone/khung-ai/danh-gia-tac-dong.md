# Đánh giá tác động · A08 Điểm an toàn lái xe (SafeScore) · capstone

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi “…” bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Nộp trước Checkpoint 2 (Ngày 10). Chạy `python3 scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: **A08 · Điểm an toàn lái xe (SafeScore)** là hệ thống AI tự xây xếp `CAP_3` (`R3a;R3b`) tính `diem_an_toan` hằng tuần (0–100) từ dữ liệu phanh gấp, tăng tốc gấp, quá tốc độ thu trên ứng dụng tài xế; kết quả được dùng để **xếp hạng an toàn, xét thưởng tháng, kỷ luật tài xế và điều chỉnh mức ưu tiên xếp chuyến (`muc_uu_tien`)**.
- Ai dùng kết quả, có người duyệt trước không: Hệ thống xếp chuyến sử dụng điểm để ưu tiên cuốc tự động; Bộ phận Thưởng và kỷ luật tài xế và Trưởng nhóm Vận hành tài xế xem điểm để xét thưởng và kỷ luật. Chủ hệ thống là **Giám đốc Vận hành tài xế**; giai đoạn thiết kế ban đầu chưa có bước duyệt thủ công trước khi hạ ưu tiên cuốc.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Toàn bộ tài xế đang hoạt động của CaseCo (ước tính **12.000–42.000 tài xế tại Việt Nam** và **tài xế tại Ba Lan** khi triển khai tại EU — nơi tài xế được xếp là người lao động chịu điều chỉnh của EU AI Act Phụ lục III điểm 4(b)), cùng **hành khách** sử dụng dịch vụ.

## 2. Dùng lại từ DPIA

Bản nháp DPIA đính kèm trong gói Checkpoint 2 đánh giá tính năng Gợi ý điểm đến. Bằng chứng được dùng lại cho SafeScore nằm ở DPIA FaceCheck và SafeScore được dẫn bên dưới. [Bản nháp DPIA Ngày 6](../dpia-nhap.md)

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): Kế thừa trực tiếp từ **DPIA Ngày 6** ([`ngay-06/dpia.md`](https://github.com/VOX304/K5-L3-Track5-Day06-TheSecondTable-PrivacyLaw/blob/d5a8bd321566c2c084b311d806e0b37faaf2ddcb/ngay-06/dpia.md), kết luận `CHAP_NHAN_CO_DIEU_KIEN`): luồng dữ liệu `app_tai_xe → kho_tai_xe → mo_hinh_safescore → he_thong_xep_chuyen / bp_thuong_ky_luat` và chặng sao lưu đám mây Singapore (yêu cầu chuyển vùng về Việt Nam hoặc lập hồ sơ Mẫu 09 gửi A05 trong 60 ngày theo Luật 91/2025 Điều 20, NĐ 356/2025 Điều 18); cơ sở pháp lý **`THOA_THUAN`** (Luật 91/2025 Điều 19 khoản 1 điểm d) chỉ áp dụng cho chấm điểm an toàn khi đang chở khách và **dừng hoàn toàn mục đích kỷ luật không có trong thỏa thuận ban đầu** (`KHONG_CO`); biện pháp tối thiểu hóa tắt GPS khi không chở khách, xử lý sự kiện cảm biến trên thiết bị, gỡ SDK thu thừa `danh_ba_dien_thoai` & `danh_sach_ung_dung`, xóa `toa_do_gps` sau 6 tháng, ẩn danh điểm sau 12 tháng và kế hoạch thông báo vi phạm trong **72 giờ** (NĐ 356 Điều 28–29).
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: DPIA Ngày 6 tập trung vào hợp pháp hóa và bảo vệ dữ liệu vị trí/cảm biến, **chưa đánh giá sâu tác động thuật toán lên sinh kế và công bằng đối xử** của tài xế: (1) sai số phần cứng (điện thoại đời cũ, giá đỡ rung) hoặc điều kiện hạ tầng (đường xấu, giờ cao điểm nội đô buộc phanh gấp để tránh tai nạn) làm tài xế chạy an toàn bị chấm điểm thấp oan; (2) tác động dây chuyền giảm thu nhập khó đảo ngược khi hạ `muc_uu_tien` cuốc tự động; (3) thiên lệch hệ thống theo khu vực địa lý, ca lái đêm/ngày hoặc nhóm tuổi/giới tính tài xế; và (4) thiếu cơ chế giải thích từng sự kiện phanh gấp và quyền con người đảo quyết định kỷ luật.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---:|---:|---|
| Nhiễu cảm biến gia tốc/GPS trên điện thoại giá rẻ hoặc phanh gấp hợp lý để tránh va chạm bị mô hình phạt điểm, tự động hạ ưu tiên xếp chuyến làm sụt giảm thu nhập hàng tuần | Tài xế dùng thiết bị cũ, tài xế chạy khung giờ cao điểm và tuyến đường phức tạp | 3 | 3 | MOT_PHAN |
| Dùng điểm an toàn chưa qua kiểm định độc lập để kỷ luật hoặc chấm dứt hợp tác khiến tài xế mất việc làm oan mà không có chứng cứ bối cảnh giao thông | Tài xế CaseCo tại Việt Nam và Ba Lan (người lao động theo EU AI Act Phụ lục III 4(b)) | 3 | 2 | KHONG |
| Thiên lệch điểm an toàn giữa các khu vực (khu vực đường xấu/ùn tắc cao bị điểm thấp hơn) hoặc theo nhóm nhân khẩu học tạo bất bình đẳng thưởng và phân bổ cuốc kéo dài | Tài xế hoạt động tại vùng hạ tầng kém hoặc nhóm tài xế chạy ca đêm | 2 | 3 | MOT_PHAN |
| Giám sát hành vi lái xe liên tục kèm thiếu minh bạch cách tính điểm tạo áp lực tâm lý, khiến tài xế ngại phanh gấp trong tình huống khẩn cấp vì sợ tụt điểm, làm giảm an toàn thực tế | Tài xế, hành khách trên xe và người tham gia giao thông | 3 | 2 | KHONG |

## 4. Quyền và lợi ích bị chạm tới

- **Quyền về việc làm, thu nhập công bằng và không bị phân biệt đối xử:** Chịu điều chỉnh của EU AI Act Phụ lục III điểm 4(b) đối với hệ thống giám sát và đánh giá hiệu suất người lao động tại Ba Lan; ảnh hưởng trực tiếp sinh kế tài xế tại Việt Nam.
- **Quyền được giải thích, khiếu nại và có con người can thiệp:** Tài xế phải biết rõ sự kiện nào làm trừ điểm, được đối chiếu bối cảnh giao thông thực tế và có người có thẩm quyền xem lại/đảo quyết định trước khi bất kỳ chế tài thu nhập hay kỷ luật nào có hiệu lực.
- **An toàn giao thông của tài xế và hành khách:** Thiết kế chấm điểm sai động lực (phạt phanh gấp bất kể bối cảnh) có thể phản tác dụng và gây nguy hiểm tính mạng.
- **Quyền riêng tư về vị trí và hoạt động ngoài giờ làm việc:** Kế thừa biện pháp tắt ghi nhận ngoài chuyến từ DPIA Ngày 6 để bảo vệ đời sống riêng tư của tài xế theo Luật 91/2025/QH15.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Sai số cảm biến điện thoại cũ và phanh gấp hợp lý gây mất thu nhập | Hiệu chuẩn ngưỡng cảm biến theo dòng thiết bị trong kiểm định độc lập (`EV-KD`); trong 6 tháng đầu **chỉ áp dụng cơ chế thưởng dương**, chưa gắn tự động hạ `muc_uu_tien` cuốc cho tới khi tỷ lệ báo sai (false positive) dưới ngưỡng phê duyệt | Giám đốc Vận hành tài xế |
| Kỷ luật hoặc cắt hợp tác oan từ điểm tự động | **Cấm dùng điểm SafeScore làm căn cứ duy nhất để kỷ luật hay khóa tài khoản** (khớp Chính sách AI mục 6 và DPIA Ngày 6); mọi quyết định xử lý vi phạm an toàn bắt buộc qua Trưởng nhóm Vận hành tài xế xem xét toàn bộ bằng chứng và cho tài xế giải trình trong 48 giờ (`EV-CN`) | Giám đốc Vận hành tài xế |
| Thiên lệch theo khu vực hạ tầng, ca lái hoặc nhóm nhân khẩu học | Chuẩn hóa điểm theo mật độ giao thông/tuyến đường; thực hiện kiểm định công bằng phân tầng (`EV-CB`, Ngày 10) trước phát hành và đặt ngưỡng chênh lệch tối đa giữa các nhóm/khu vực trong kế hoạch giám sát (`EV-GS`) | Giám đốc Vận hành tài xế |
| Thiếu minh bạch và tác dụng ngược lên an toàn giao thông | Hiển thị bảng phân rã sự kiện an toàn (thời điểm, đoạn đường, loại sự kiện) ngay trong app kèm nút "Báo phanh tránh nguy hiểm" để miễn trừ điểm; công bố thông báo minh bạch (`EV-MB`) và theo dõi chỉ số tai nạn thực tế hằng tháng | Giám đốc Chăm sóc khách hàng |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Sau khi tách mục đích kỷ luật, chỉ chạy thưởng dương giai đoạn đầu, chuẩn hóa cảm biến và bật quyền giải trình từng sự kiện, rủi ro bất công thu nhập giảm xuống **mức thấp–trung bình**; rủi ro còn lại đáng chú ý nhất là sai số đo lường giữa các dòng điện thoại khác nhau và chênh lệch điểm theo điều kiện hạ tầng giao thông cần được giám sát định kỳ hằng tháng và kiểm định lại sau 12 tháng.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Kiến nghị Ủy ban Quản trị AI **chấp nhận có điều kiện** (không duyệt phát hành đại trà khi chưa đủ bằng chứng): (1) Hoàn tất toàn bộ 6 điều kiện bảo vệ dữ liệu từ DPIA Ngày 6 (tắt GPS ngoài chuyến, gỡ SDK thu thừa, chuyển sao lưu về VN/nộp Mẫu 09, lịch xóa GPS 6 tháng, kế hoạch báo vi phạm 72 giờ); (2) Nộp đủ báo cáo kiểm định độc lập (`EV-KD`), kiểm định công bằng theo thiết bị/khu vực/nhóm người (`EV-CB` — hoàn thiện ở Ngày 10), Model Card (`EV-MC`), thiết kế giám sát con người (`EV-CN`), kế hoạch giám sát ngưỡng dừng (`EV-GS`) và ý kiến Pháp chế EU AI Act (`EV-PC`); (3) Chạy giai đoạn 1 tối thiểu 6 tháng **chỉ áp dụng thưởng an toàn**, tuyệt đối chưa kích hoạt hạ ưu tiên cuốc hay kỷ luật; (4) Thẩm định lại bởi Ủy ban Quản trị AI muộn nhất vào `2027-09` trước khi cân nhắc mở rộng mục đích.
