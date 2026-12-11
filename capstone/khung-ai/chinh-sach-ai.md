# Chính sách AI của CaseCo · bản phác thảo

> Một đến hai trang. Thay mọi “…” bằng nội dung của nhóm, mỗi mục vài gạch đầu dòng. Khung và câu hỏi của từng mục: `du-lieu/khung-chinh-sach-ai.md`.
> Bắt đầu từ ba mục cấm nhóm viết ở chu trình 2. Chạy `python3 scripts/kiem_so_dang_ky.py`.

## 1. Mục đích và phạm vi

- Thiết lập quy tắc quản trị thống nhất cho toàn bộ vòng đời hệ thống AI tại CaseCo nhằm bảo đảm an toàn, công bằng, minh bạch và tuân thủ **Luật Trí tuệ nhân tạo 134/2025/QH15** (Nghị định 142/2026/NĐ-CP, QĐ 33/2026/QĐ-TTg), **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** (Nghị định 356/2025/NĐ-CP) và **EU AI Act (Quy định 2024/1689)** khi mở rộng sang Ba Lan.
- Áp dụng cho mọi hệ thống AI theo định nghĩa tại EU AI Act Điều 3 và Luật 134/2025: bao gồm hệ thống CaseCo **tự xây** (như DriverFast, SafeScore, BonusFit), **mua hoặc tích hợp API/SDK bên thứ ba** (như FaceCheck, TomTat, Chatbot), và **công cụ AI công cộng** nhân viên sử dụng trong công việc (cấm đưa dữ liệu lớp `NOI_BO`, `MAT`, `HAN_CHE` vào AI công cộng theo Charter Ngày 5).

## 2. Nguyên tắc

- **Con người giữ quyền quyết định cuối cùng và trách nhiệm giải trình:** Hệ thống AI không thay thế thẩm quyền của chủ hệ thống nghiệp vụ; mọi hệ thống tác động trực tiếp đến việc làm, thu nhập hoặc quyền sử dụng dịch vụ phải có thiết kế giám sát của con người (`EV-CN`) và kênh khiếu nại có phản hồi đúng hạn.
- **Công bằng và không phân biệt đối xử (kiểm được):** Cấm đưa thuộc tính nhạy cảm và biến thay thế vào đặc trưng mô hình; mọi hệ thống `CAP_3` bắt buộc có kiểm định công bằng theo nhóm (`EV-CB`) với ngưỡng chênh lệch chấp nhận được trước khi phát hành.
- **Minh bạch và giải thích được (kiểm được):** Mọi hệ thống tương tác trực tiếp với khách hàng/tài xế hoặc tạo nội dung AI phải gắn nhãn và thông báo rõ (`EV-MB`, NĐ 142/2026 Điều 9 & 16–18, EU AI Act Điều 50); mọi mô hình `CAP_3` bắt buộc có Datasheet (`EV-DS`) và Model Card (`EV-MC`) ghi rõ giới hạn sử dụng.
- **An toàn, bảo vệ dữ liệu và thách thức độc lập (kiểm được):** Tuân thủ tối thiểu hóa dữ liệu và DPIA Ngày 6; mọi mô hình `CAP_3` chỉ được triển khai sau khi vượt qua kiểm định độc lập (`EV-KD`) của tuyến 2 và có ngưỡng dừng tự động (`EV-GS`).

## 3. Vai trò

- **Tuyến 1 (Sở hữu rủi ro):** Lãnh đạo nghiệp vụ làm **Chủ hệ thống** (`CHU_HT`, ví dụ Giám đốc Vận hành, Giám đốc Vận hành tài xế, Giám đốc Chăm sóc khách hàng, Giám đốc Sản phẩm khách hàng, Trưởng phòng Tuyển dụng tài xế) chịu trách nhiệm cuối cùng về rủi ro của hệ thống mình dùng; Nhóm Khoa học dữ liệu (`CTO`) xây dựng mô hình và tài liệu kỹ thuật nhưng **không** làm chủ hệ thống và **không** tự kiểm định.
- **Tuyến 2 (Chuyên môn và thách thức độc lập):** **Phòng Rủi ro AI** (`RR_AI`, báo cáo `CRO`) soạn chính sách, giữ sổ đăng ký AI, tiếp nhận/phân cấp và duyệt `CAP_2`; **Nhóm Kiểm định mô hình** (`KD`, báo cáo `CRO` — tuyệt đối không báo cáo `CTO`) thực hiện kiểm định độc lập và ký `EV-KD` nhưng **không phê duyệt**; **DPO** (báo cáo `GC`) duyệt DPIA và đồng phê duyệt mọi hệ thống `CAP_2`/`CAP_3` có dữ liệu cá nhân; **Pháp chế** ban hành ý kiến luật (`EV-PC`).
- **Ủy ban Quản trị AI (`UB_AI`):** Do **Giám đốc Rủi ro (`CRO`)** làm Chủ tịch, thành viên gồm Pháp chế, DPO, Công nghệ và các Giám đốc nghiệp vụ; nối trực tiếp với Hội đồng quản trị dữ liệu Ngày 2 (dùng chung danh mục, owner và nhịp họp); phê duyệt mọi hệ thống `CAP_3`, phê duyệt chính sách và có quyền dừng hệ thống đang chạy.
- **Tuyến 3 và Cơ quan quản trị:** **Kiểm toán nội bộ** báo cáo trực tiếp **Ủy ban Kiểm toán thuộc HĐQT (`UB_KT`)**, định kỳ hằng năm kiểm toán cả tuyến 1 và tuyến 2 (đối chiếu sổ đăng ký với production, kiểm tra thách thức thực chất và chống governance theatre).

## 4. Phân cấp rủi ro

- CaseCo áp dụng bốn mức phân cấp nội bộ xét từ trên xuống theo `du-lieu/quy-tac-phan-cap.md` (chặt hơn sàn luật VN khi cần bảo vệ tài xế):
  - **`CAM` (`R0`):** Khớp bất kỳ sử dụng bị cấm nào (`CM1–CM5`) → từ chối ngay ở bước tiếp nhận.
  - **`CAP_3` (Cao):** Khớp ít nhất một trong ba quy tắc: **`R3a`** bậc EU AI Act là rủi ro cao (Phụ lục III) hoặc Luật 134/2025 là rủi ro cao (QĐ 33/2026/QĐ-TTg); **`R3b`** ra hoặc hỗ trợ trực tiếp/gián tiếp quyết định về việc làm, thu nhập, ưu tiên cuốc, khóa tài khoản hay quyền dùng dịch vụ của một người cụ thể; **`R3c`** xử lý dữ liệu sinh trắc học.
  - **`CAP_2` (Trung bình):** Không thuộc `CAP_3`, và khớp **`R2a`** xử lý dữ liệu cá nhân (kể cả định danh gián tiếp như biển số, tên trong biên bản), **`R2b`** tương tác trực tiếp với khách hàng/tài xế hoặc hiển thị nội dung AI tạo (NĐ 142/2026 Điều 9), hoặc **`R2c`** dùng mô hình/dịch vụ AI bên thứ ba.
  - **`CAP_1` (Thấp — `R1`):** Không khớp quy tắc nào ở trên (dữ liệu đã gộp không cá nhân, phục vụ nội bộ).

## 5. Phê duyệt và bằng chứng

- **`CAP_3`:** **Ủy ban Quản trị AI (`UB_AI`)** phê duyệt sau khi `KD` ký báo cáo kiểm định độc lập (`EV-KD`); bắt buộc **DPO** đồng phê duyệt khi có DLCN. Bằng chứng tối thiểu: `EV-HS`, `EV-AIIA`, `EV-DS`, `EV-KD`, `EV-MC`, `EV-GS`, `EV-CN`, `EV-PC` (thêm `EV-DPIA` nếu có DLCN, `EV-NCC` nếu dùng bên thứ ba, `EV-CB` khi tác động nhóm người).
- **`CAP_2`:** **Trưởng phòng Rủi ro AI (`RR_AI`)** phê duyệt; bắt buộc **DPO** đồng phê duyệt khi khớp `R2a`. Bằng chứng tối thiểu: `EV-HS`, `EV-TDG` (thêm `EV-DPIA` nếu `R2a`, `EV-MB` nếu `R2b`, `EV-NCC` nếu `R2c`).
- **`CAP_1`:** **Chủ hệ thống (`CHU_HT`)** tự phê duyệt với tối thiểu `EV-HS`, `EV-TDG` và ghi nhận vào sổ đăng ký AI.
- **Tách nhiệm vụ bắt buộc:** Chủ hệ thống không bao giờ tự phê duyệt hệ thống `CAP_2` hoặc `CAP_3`, và không tự chấp nhận rủi ro mức Trung bình/Cao của hệ thống `CAP_3`; mọi chấp nhận rủi ro mức Cao trên hệ thống `CAP_3` chỉ thuộc thẩm quyền `UB_AI`.

## 6. Sử dụng bị cấm

- **Cấm 1 (Suy luận cảm xúc/thái độ sinh trắc học — `CM1`):** Không dùng mô hình AI phân tích khuôn mặt, giọng nói hay dữ liệu sinh trắc từ bản ghi âm tổng đài hoặc camera cabin để suy luận cảm xúc, mức bực bội hay thái độ của tài xế và nhân viên nhằm xếp ưu tiên cuốc, thưởng hoặc kỷ luật (ngoại lệ duy nhất: phát hiện buồn ngủ/mất tập trung vì an toàn được `UB_AI` duyệt riêng). *Kiểm tại phiếu `EV-HS`, báo cáo `EV-KD` và kiểm toán nhật ký API.*
- **Cấm 2 (Thuộc tính nhạy cảm và biến thay thế — `CM2`):** Không đưa dân tộc, tôn giáo, quốc tịch hay biến thay thế cho chúng (quê quán, họ, nơi sinh trên CCCD) vào đặc trưng huấn luyện hoặc quyết định của mọi mô hình về tài xế và khách hàng (DriverFast, SafeScore, BonusFit, PayLater); chỉ giữ riêng cho kiểm định công bằng (`EV-CB`). *Kiểm qua danh sách biến trong `EV-DS`, `EV-MC` và mã nguồn tại `EV-KD`.*
- **Cấm 3 (Tự động khóa/từ chối không người xem lại & chấm điểm ngoài nền tảng — `CM3`):** Không dùng điểm AI (SafeScore, FaceCheck, DriverFast) để tự động khóa tài khoản hoặc từ chối hồ sơ khi chưa có người xem lại trong 24 giờ và kênh khiếu nại; không thu thập dữ liệu mạng xã hội hoặc danh bạ ngoài nền tảng CaseCo để chấm điểm quyền làm việc hay dùng dịch vụ. *Kiểm qua `EV-HS`, `EV-CN` và kiểm toán mẫu nhật ký khóa tài khoản hằng quý.*
- **Cấm 4 (Thu thập ảnh khuôn mặt không chọn lọc & thao túng quá giờ an toàn — `CM4`, `CM5`):** Không quét/thu thập ảnh khuôn mặt không chọn lọc từ internet hay camera để tạo tập nhận dạng; không dùng kỹ thuật thao túng để thúc ép tài xế nhận cuốc khi đã vượt giờ lái an toàn. *Kiểm qua `EV-DS`, `EV-AIIA` và kiểm thử trần giờ lái trong `EV-KD`.*
- **Cấm 5 (DriverFast tự động từ chối ứng viên — chu trình 2):** Không dùng điểm của DriverFast hay bất kỳ mô hình chấm hồ sơ nào để tự động từ chối hồ sơ ứng tuyển tài xế khi chưa có nhân viên tuyển dụng xem lại và ký quyết định cuối. *Kiểm tại phiếu `EV-HS` (trường "Ai dùng kết quả"), thiết kế `EV-CN` và kiểm toán nhật ký quyết định: mỗi hồ sơ bị từ chối có mã nhân viên đã duyệt.*
- **Cấm 6 (Ảnh FaceCheck chỉ dùng để xác thực — chu trình 2):** Không đưa ảnh hay vector khuôn mặt tài xế thu từ FaceCheck vào mô hình hay công cụ AI nào khác ngoài xác thực trước ca, kể cả để thử nghiệm hay để nhà cung cấp huấn luyện lại. *Kiểm qua nguồn dữ liệu trong `EV-HS`, `EV-DS`, điều khoản `EV-NCC` và nhật ký truy cập kho ảnh.*
- **Cấm 7 (Mục tiêu thưởng đẩy lái quá giờ an toàn — chu trình 2):** Không dùng giờ trực tuyến, số giờ lái liên tục hay dấu hiệu mệt mỏi để đặt mục tiêu số chuyến hoặc mức thưởng (BonusFit, SafeScore) khiến tài xế phải lái quá giờ lái an toàn mới đạt thưởng. *Kiểm qua danh sách biến và trần số chuyến trong `EV-KD`, và chỉ số tỷ lệ tài xế lái quá giờ trong `EV-GS`.*

## 7. Sổ đăng ký và tiếp nhận

- Mọi hệ thống AI mới, bản nâng cấp phiên bản lớn hoặc thay đổi mục đích sử dụng của hệ thống đang chạy đều phải nộp **phiếu tiếp nhận (`EV-HS`)** tới Phòng Rủi ro AI **trước khi** xây dựng, ký hợp đồng mua hoặc triển khai lên production; không có hệ thống "ngoài sổ" (shadow AI) được phép cấp quyền hạ tầng sản xuất.
- **Phòng Rủi ro AI** giữ và duy trì `capstone/khung-ai/so-dang-ky-ai.csv` gồm đủ các trường bắt buộc: mã, tên, mục đích, chủ sở hữu (chức danh tuyến 1), bậc EU, mức VN, cấp nội bộ, quy tắc khớp, người phê duyệt, trạng thái, tháng kiểm định gần nhất, phiên bản đang chạy và tháng thẩm định lại.
- Đối chiếu tự động giữa sổ đăng ký và nhật ký triển khai production hằng quý để kịp thời phát hiện hệ thống lệch phiên bản, đổi mục đích hoặc quá hạn thẩm định lại.

## 8. Giám sát, thẩm định lại, ngoại lệ

- **Nhịp thẩm định lại:** Tối đa **12 tháng/lần** với hệ thống `CAP_3`, **24 tháng/lần** với hệ thống `CAP_2`, và **`KHI_DOI_MUC_DICH`** với hệ thống `CAP_1`; bắt buộc thẩm định lại đột xuất ngay khi đổi mục đích, mở rộng sang thị trường mới (như Ba Lan), nâng cấp phiên bản lớn hoặc sau sự cố nghiêm trọng.
- **Kế hoạch khắc phục hệ thống `CAP_3` chưa kiểm định:** Các hệ thống `CAP_3` ở trạng thái chờ phê duyệt (`A08`, `A10`, `A11`) không được phát hành bản mới khi chưa có `EV-KD`; mọi hệ thống `CAP_3` đang chạy (`A05`) phải hoàn tất kiểm định lại đúng hạn `2027-09` và chuyển quyền sở hữu về tuyến 1 (`Giám đốc Vận hành`).
- **Báo cáo sự cố và kênh tiếp nhận:** Vận hành kênh tiếp nhận báo cáo sự cố AI cho nhân viên, tài xế và khách hàng; sự cố nghiêm trọng báo cáo sơ bộ trong **72 giờ** (khẩn cấp) hoặc **5 ngày làm việc** và báo cáo chính thức trong **15 ngày** (NĐ 142/2026 Điều 19), đồng bộ mốc **72 giờ** báo chủ thể và Cục A05 khi lộ dữ liệu vị trí/sinh trắc (NĐ 356/2025 Điều 28–29).
- **Quản lý ngoại lệ:** Không cấp ngoại lệ cho mục 6 (Sử dụng bị cấm). Mọi ngoại lệ tạm thời về thời hạn bằng chứng chỉ do **Ủy ban Quản trị AI (`UB_AI`)** (với `CAP_3`) hoặc **Giám đốc Rủi ro (`CRO`)** (với `CAP_2`) phê duyệt bằng văn bản có ngày hết hạn tối đa 90 ngày và ghi vào sổ theo dõi ngoại lệ để Kiểm toán nội bộ rà soát.

## 9. Chủ sở hữu chính sách

- **Chủ sở hữu văn bản chính sách:** **Trưởng phòng Rủi ro AI** (soạn thảo, duy trì và theo dõi tuân thủ hằng quý).
- **Cấp phê duyệt:** **Ủy ban Quản trị AI** (Chủ tịch: **Giám đốc Rủi ro — `CRO`**) phê duyệt ban hành và báo cáo định kỳ lên **Ủy ban Kiểm toán thuộc HĐQT (`UB_KT`)**.
- **Hiệu lực và ngày rà soát tiếp theo:** Bản phác thảo v0.9 lập ngày `2026-12-10`, trình phê duyệt trước Checkpoint 2; rà soát định kỳ hằng năm (kỳ tới: `2027-12-10`) hoặc đột xuất khi có văn bản hướng dẫn mới của Luật 134/2025 hay EU AI Act.
