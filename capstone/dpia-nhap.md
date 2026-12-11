# Capstone · Bản nháp DPIA · Nhóm TheSecondTable

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6. Thay mọi "…" rồi chạy `python3 -m labkit --capstone`.

## 1 · Mô tả

- Tính năng: **Gợi ý điểm đến tự động cho hành khách trên app CaseCo** (huấn luyện mô hình học máy từ ảnh chụp quý `tap_huan_luyen_goi_y` lấy từ `kho_phan_tich`, dự đoán nhanh điểm đến quen thuộc theo khung giờ và khu vực đón; kết nối trực tiếp với catalog `chuyen_di` Ngày 3–5 và yêu cầu phản đối `Y05` Ngày 6) · Bên kiểm soát: **Công ty CaseCo** (Owner nghiệp vụ chính: `Chủ tịch hội đồng dữ liệu` cho `chuyen_di.lich_su_chuyen` và `Trưởng khối Vận hành` cho `chuyen_di.diem_don_vi_do_kinh_do`) · Bên xử lý, bên thứ ba: Nội bộ CaseCo xử lý huấn luyện và phục vụ mô hình tại máy chủ Việt Nam; lưu ý dữ liệu gốc trên `app_dat_xe` có chặng sao lưu hằng tuần tới `sao_luu` (bên xử lý đám mây vùng **Singapore**) và phải chặn tuyệt đối hành vi tự xuất Excel từ `kho_phan_tich` sang bên thứ ba như sự cố `file_excel_doi_tac`.

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| `app_dat_xe` | `kho_phan_tich` | `khach_id`; `lich_su_chuyen`; `diem_don_vi_do_kinh_do` (`vi_tri`); `thoi_diem_chuyen` | VN | CASECO |
| `kho_phan_tich` | `tap_huan_luyen_goi_y` | `khach_id` (token hóa); `lich_su_chuyen`; `diem_don_vi_do_kinh_do` (làm tròn ô/phường) | VN | CASECO |
| `tap_huan_luyen_goi_y` | `mo_hinh_goi_y_app` | Đặc trưng chuỗi chuyến đi và xác suất điểm đến theo khung giờ, vùng | VN | CASECO |
| `app_dat_xe` | `sao_luu` | `ho_ten`; `so_dien_thoai`; `email`; `lich_su_chuyen`; `vi_tri` (sao lưu hằng tuần CSDL nguồn) | NUOC_NGOAI (Singapore) | BEN_XU_LY |

*(Dữ liệu nhạy cảm trong luồng: `diem_don_vi_do_kinh_do` / `vi_tri` theo Nghị định 356/2025/NĐ-CP khoản 1 Điều 4 điểm h; ngoài ra `lich_su_chuyen` được CaseCo nâng lên lớp `HAN_CHE` ở Ngày 5 vì có thể suy ra thói quen sinh hoạt, y tế, tôn giáo.)*

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Thực hiện chuyến đi đặt xe, ghép tài xế và tính cước (mục đích thu thập ban đầu trên `app_dat_xe`) | `THOA_THUAN` — Luật 91/2025/QH15, Điều 19 khoản 1 điểm d | `khach_id`; `diem_don_vi_do_kinh_do`; `gia_cuoc_vnd`; `trang_thai` |
| Huấn luyện và vận hành mô hình cá nhân hóa gợi ý điểm đến (`tap_huan_luyen_goi_y`) | `DONG_Y` riêng — Luật 91/2025/QH15, Điều 9 và Nghị định 356/2025/NĐ-CP, Điều 6 (ô chưa tick sẵn, tự nguyện, không gắn với quyền đặt xe, rút lại/phản đối ngay trong Cài đặt) | `khach_id` (token hóa); `lich_su_chuyen` (chỉ chuyến của khách đã đồng ý và chưa phản đối `opt_out_training`); `vi_tri` làm tròn theo vùng/ô lưới |
| Gợi ý điểm đến phổ biến theo khu vực (không cá nhân hóa, gộp cấp quận/vùng) | `THOA_THUAN` / dữ liệu đã ẩn danh hóa hoàn toàn (không còn nhận diện từng cá nhân, đạt ngưỡng gộp tối thiểu `k ≥ 5, l ≥ 2`) | Số lượng chuyến đã gộp theo vùng và khung giờ (không có `khach_id`) |

*(Lưu ý: Mục đích huấn luyện mô hình cá nhân hóa **không** tự động nằm trong `THOA_THUAN` đặt xe ban đầu; nếu chưa xin `DONG_Y` riêng hợp lệ thì không được đưa dữ liệu cá nhân vào `tap_huan_luyen_goi_y`.)*

## 4 · Cần thiết

- Trường thu thập mà không mục đích nào cần: Các trường định danh trực tiếp (`ho_ten`, `so_dien_thoai`, `email`) và tọa độ GPS thô từng giây (`diem_gps_tho`) không cần cho bài toán gợi ý điểm đến → tuyệt đối không chép sang `tap_huan_luyen_goi_y`; đồng thời lọc bỏ các điểm đến thuộc nhóm cực nhạy cảm (bệnh viện chuyên khoa, cơ sở tôn giáo, địa chỉ nhạy cảm) khỏi bộ gợi ý tự động nếu người dùng không chủ động ghim địa chỉ quen thuộc.
- Cách ít xâm phạm hơn đã cân nhắc: (1) Với đa số hành khách chưa bật cá nhân hóa, dùng mô hình phổ biến theo khu vực đã ẩn danh hóa (`k ≥ 5, l ≥ 2` như Chu trình 3) kết hợp danh sách "Địa chỉ đã lưu" do khách tự nhập; (2) Với khách chủ động tick `DONG_Y`, chỉ làm tròn tọa độ về ô lưới/phường, dùng `khach_id` dạng token hóa (`TK_...`, khóa do Data Engineering giữ trong KMS tách khỏi nhóm khoa học dữ liệu theo Ngày 5), hoặc ưu tiên tính gợi ý cục bộ trên điện thoại (on-device) và cài cờ `opt_out_training` ở tầng `kho_phan_tich` để yêu cầu phản đối (`Y05`) có hiệu lực ngay trong vòng 15 ngày (NĐ 356 Điều 5).

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---:|---:|---|---|---:|
| Dùng lịch sử chuyến đi thu cho mục đích đặt xe để huấn luyện AI mà chưa có đồng ý riêng hợp lệ (`SAI_MUC_DICH`) | 3 | 3 | Thiết kế màn hình xin `DONG_Y` riêng đạt đủ 5 điều kiện (tương tự Màn hình B), lưu log thời điểm và phiên bản; chặn pipeline ETL `kho_phan_tich → tap_huan_luyen_goi_y` với mọi bản ghi chưa có cờ đồng ý hợp lệ | Chủ tịch hội đồng dữ liệu | 2 (1×2) |
| Lộ lịch trình và điểm đến nhạy cảm (bệnh viện, nhà riêng, tôn giáo) qua tọa độ chi tiết hoặc chuỗi lịch sử chuyến (`LO_LOT`) | 2 | 3 | Xếp lớp `HAN_CHE` theo Ngày 5, làm tròn tọa độ cấp ô lưới/phường, loại bỏ định danh trực tiếp, dùng `khach_id` token hóa, bật audit log truy cập và kế hoạch báo sự cố trong 72 giờ (NĐ 356 Điều 28–29) | Trưởng khối Vận hành | 3 (1×3) |
| Khách phản đối huấn luyện (như `Y05`) nhưng ảnh chụp dữ liệu hằng quý từ `kho_phan_tich` lại kéo ngược dữ liệu cũ vào `tap_huan_luyen_goi_y` (`KHONG_MINH_BACH` / vi phạm quyền chủ thể) | 3 | 2 | Gắn bảng lọc `opt_out_training` bắt buộc ở đầu pipeline chụp quý, tự động xóa khỏi snapshot hiện tại trong 15 ngày (NĐ 356 Điều 5) và huấn luyện lại mô hình theo lịch quý không chứa dữ liệu khách đã phản đối | DPO | 2 (1×2) |
| Mô hình gợi ý ghi nhớ quá khớp (memorization) hoặc hiển thị điểm đến nhạy cảm ngoài ý muốn trên màn hình chia sẻ điện thoại (`QUYET_DINH_TU_DONG`) | 2 | 2 | Áp ngưỡng tần suất tối thiểu (`k ≥ 5`) cho mẫu chung, lọc danh sách điểm đến nhạy cảm khỏi gợi ý tự động, cho phép khách xóa từng gợi ý một chạm trên app và chuẩn bị đánh giá tác động AI ở Checkpoint 2 (Ngày 10) | Trưởng khối Vận hành | 2 (1×2) |
| Rò rỉ từ sao lưu đám mây Singapore (`sao_luu`) chưa có hồ sơ Mẫu 09 hoặc nhân viên tự ý xuất Excel từ `kho_phan_tich` sang bên thứ ba (`CHUYEN_NUOC_NGOAI`) | 2 | 3 | Hoàn thiện hồ sơ chuyển dữ liệu ra nước ngoài Mẫu số 09 gửi A05 trong 60 ngày (hoặc đưa `sao_luu` về VN), tắt quyền xuất CSV/Excel trực tiếp trên `kho_phan_tich` và áp lịch xóa snapshot huấn luyện sau 12 tháng | Trưởng ban Pháp chế | 3 (1×3) |

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): **Chấp nhận có điều kiện (`CHAP_NHAN_CO_DIEU_KIEN`).** Chỉ cho phép huấn luyện và phát hành mô hình gợi ý điểm đến cá nhân hóa sau khi hoàn tất 4 điều kiện: (1) Có màn hình xin `DONG_Y` riêng hợp lệ (ô chưa tick sẵn, tự nguyện, lưu bằng chứng) cho mục đích `HUAN_LUYEN`; (2) Cài bộ lọc `opt_out_training` trên `kho_phan_tich` bảo đảm xử lý yêu cầu phản đối như `Y05` trong hạn 15 ngày và không kéo ngược vào ảnh chụp quý sau; (3) Làm tròn tọa độ, token hóa `khach_id`, loại bỏ điểm đến nhạy cảm và đặt thời hạn lưu 12 tháng cho snapshot huấn luyện; (4) Tắt quyền xuất tệp tự do trên `kho_phan_tich` và hoàn thiện hồ sơ Mẫu 09 cho chặng `sao_luu` Singapore (hoặc chuyển sao lưu về Việt Nam).
- Soát chéo: owner trong DPIA trùng owner trong RACI, catalog, phân loại? **Khớp 100%** với bộ chức danh thống nhất trong [charter-v0.md](van-hanh/charter-v0.md) và fork Ngày 5 (`phan-loai-truong.csv`, `lich-luu-giu.csv`): `Chủ tịch hội đồng dữ liệu` sở hữu `chuyen_di.lich_su_chuyen` và chương trình quản trị dữ liệu; `Trưởng khối Vận hành` sở hữu `chuyen_di.diem_don_vi_do_kinh_do` và vận hành sản phẩm đặt xe; `DPO` chịu trách nhiệm giám sát quyền chủ thể/DPIA; `Trưởng ban Pháp chế` chịu trách nhiệm hồ sơ pháp lý và xử lý chuyển ra nước ngoài; tuyệt đối không ghi `Data Engineering` hay `IT` làm owner.
- Người ký: Chủ tịch hội đồng dữ liệu · Trưởng khối Vận hành · DPO (Nhân sự bảo vệ dữ liệu cá nhân CaseCo) · Ngày: 2026-12-07
