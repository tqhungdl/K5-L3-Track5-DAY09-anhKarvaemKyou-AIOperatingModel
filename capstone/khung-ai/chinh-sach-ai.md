# Chính sách AI của CaseCo · bản phác thảo

> Một đến hai trang. Thay mọi “…” bằng nội dung của nhóm, mỗi mục vài gạch đầu dòng. Khung và câu hỏi của từng mục: `du-lieu/khung-chinh-sach-ai.md`.
> Bắt đầu từ ba mục cấm nhóm viết ở chu trình 2. Chạy `python3 scripts/kiem_so_dang_ky.py`.

## 1. Mục đích và phạm vi

- Chính sách quy định ai sở hữu, kiểm định, phê duyệt và giám sát hệ thống AI tại CaseCo, dựa trên bằng chứng nào.
- Áp dụng cho hệ thống CaseCo tự xây, mua hoặc thuê ngoài, và công cụ AI công cộng mà nhân viên dùng cho công việc; ở mọi thị trường CaseCo hoạt động.
- "Hệ thống AI" là hệ thống dùng mô hình để suy ra từ dữ liệu đầu vào các dự báo, điểm số, nội dung, đề xuất hoặc quyết định. Câu hỏi cho Pháp chế: định nghĩa này đã khớp EU AI Act Điều 3 và Luật 134/2025/QH15 chưa?
- Chính sách bổ sung, không thay thế quy định về dữ liệu cá nhân và DPIA.

## 2. Nguyên tắc

- **Có người chịu trách nhiệm:** mỗi hệ thống có một chủ hệ thống là chức danh nghiệp vụ, ghi trong sổ đăng ký.
- **Con người quyết định:** từ chối hồ sơ hoặc khóa tài khoản chỉ có hiệu lực sau khi một người có quyền đảo kết quả đã xem lại, trừ tạm khóa vì an toàn ở mục 6.3; nhật ký ghi người duyệt, lý do và thời điểm.
- **Công bằng:** hệ thống cấp 3 ra hoặc hỗ trợ quyết định về người phải có kiểm định công bằng theo nhóm người (`EV-CB`) trước khi phê duyệt.
- **Minh bạch:** người dùng được thông báo khi tương tác với AI hoặc xem nội dung do AI tạo (`EV-MB`); người bị ảnh hưởng bởi quyết định có kênh khiếu nại.
- **Thách thức độc lập:** người kiểm định không xây mô hình và không báo cáo cho người quản lý nhóm xây.

## 3. Vai trò

- **Tuyến 1:** giám đốc nghiệp vụ là chủ hệ thống, sở hữu rủi ro, nộp phiếu và bằng chứng. Nhóm Khoa học dữ liệu xây mô hình và tài liệu kỹ thuật, không phải chủ hệ thống.
- **Tuyến 2:** Phòng Rủi ro AI nhận phiếu, phân cấp, giữ sổ và thách thức tuyến 1. Nhóm Kiểm định mô hình ký báo cáo kiểm định, báo cáo cho Giám đốc Rủi ro và không phê duyệt. DPO đồng phê duyệt khi có dữ liệu cá nhân.
- **Tuyến 3:** Kiểm toán nội bộ đánh giá độc lập tuyến 1 và tuyến 2, báo cáo Ủy ban Kiểm toán thuộc HĐQT.
- **Ủy ban Quản trị AI:** do Giám đốc Rủi ro chủ trì, phê duyệt hệ thống cấp 3. HĐQT chịu trách nhiệm cuối cùng và đặt khẩu vị rủi ro.
- Chi tiết: [bảng ba tuyến](../../ngay-09/ba-tuyen.csv).

## 4. Phân cấp rủi ro

Sàng lọc sử dụng bị cấm trước (R0), rồi xét từ cấp cao xuống và ghi mọi quy tắc khớp.

| Cấp | Khi nào |
|---|---|
| `CAM` | R0: khớp một mục cấm CM1–CM5 |
| `CAP_3` | R3a: rủi ro cao theo EU AI Act hoặc Luật 134/2025 · R3b: ra hoặc hỗ trợ quyết định về việc làm, thu nhập, khóa tài khoản hay quyền dùng dịch vụ của một người · R3c: xử lý dữ liệu sinh trắc học |
| `CAP_2` | Không thuộc cấp 3, và R2a: có dữ liệu cá nhân · R2b: tương tác với khách hàng, tài xế hoặc cho họ thấy nội dung do AI tạo · R2c: dùng mô hình, dịch vụ AI của bên thứ ba |
| `CAP_1` | R1: không khớp quy tắc nào ở trên |

- Cấp nội bộ có thể cao hơn mức theo luật Việt Nam: SafeScore và DriverFast ở mức thấp tại Việt Nam nhưng thuộc cấp 3 theo R3a, R3b.

## 5. Phê duyệt và bằng chứng

| Cấp | Người phê duyệt | Bằng chứng tối thiểu |
|---|---|---|
| `CAP_3` | Ủy ban Quản trị AI, sau báo cáo của Nhóm Kiểm định; thêm DPO nếu có dữ liệu cá nhân | `EV-HS`, `EV-AIIA`, `EV-DS`, `EV-KD`, `EV-MC`, `EV-GS`, `EV-CN`, `EV-PC`; thêm `EV-DPIA` nếu có dữ liệu cá nhân, `EV-NCC` nếu dùng bên thứ ba; `EV-CB` nếu quyết định về người (mục 2) |
| `CAP_2` | Trưởng phòng Rủi ro AI; thêm DPO nếu khớp R2a | `EV-HS`, `EV-TDG`; thêm `EV-DPIA` nếu R2a, `EV-MB` nếu R2b, `EV-NCC` nếu R2c |
| `CAP_1` | Chủ hệ thống | `EV-HS`, `EV-TDG` |
| `CAM` | Trưởng phòng Rủi ro AI ghi nhận từ chối, báo Ủy ban | `EV-HS` |

- Chủ hệ thống không tự phê duyệt hệ thống cấp 2 hay cấp 3.
- Thiếu bằng chứng thì trả lại hồ sơ, ghi rõ thiếu gì, ai nộp và hạn nộp.

## 6. Sử dụng bị cấm

CaseCo không dùng AI để:

1. Suy luận cảm xúc, thái độ, mức hài lòng của tài xế hay nhân viên từ khuôn mặt, giọng nói hay dữ liệu sinh trắc (CM1). Ngoại lệ duy nhất: phát hiện buồn ngủ, mất tập trung vì an toàn, đã được Ủy ban duyệt riêng.
2. Dùng dân tộc, tôn giáo, quốc tịch hoặc biến thay thế cho chúng trong quyết định về một người (CM2).
3. Tự động từ chối hồ sơ ứng tuyển hoặc khóa tài khoản tài xế khi chưa có người có quyền đảo kết quả xem lại. Ngoại lệ duy nhất: tạm khóa khi có nguy hiểm tức thời về an toàn, phải có người xem lại trong 24 giờ, quá hạn thì tự mở khóa. Mục này được thêm ngoài CM1–CM5.
4. Cho điểm một người từ hành vi ngoài nền tảng CaseCo, như mạng xã hội hay danh bạ, để quyết định quyền dùng dịch vụ hay nhận việc (CM3).
5. Thu thập ảnh khuôn mặt không chọn lọc từ internet hay camera để xây dữ liệu nhận dạng (CM4).
6. Thao túng người dùng bằng kỹ thuật họ không nhận ra để họ làm điều có hại cho chính họ, như nhận cuốc khi đã quá giờ lái an toàn (CM5).

Lý do và cách kiểm của ba mục đầu: [ba sử dụng bị cấm](../../ngay-09/cam-su-dung.md). Mục 3 chưa có mã sàng lọc trong quy tắc tiếp nhận hiện hành nên không gán `CAM/R0`: đề xuất vẫn được phân cấp (`CAP_3` theo R3b), và Ủy ban không phê duyệt khi thiết kế chưa có bước người duyệt.

## 7. Sổ đăng ký và tiếp nhận

- Mọi hệ thống AI mới và mọi thay đổi mục đích phải có phiếu tiếp nhận trước khi xây hoặc mua.
- Phòng Rủi ro AI giữ [sổ đăng ký](so-dang-ky-ai.csv), cập nhật khi nhận phiếu và rà soát hằng tháng trước phiên họp Ủy ban.
- Trường bắt buộc: mã, tên, mục đích, chủ sở hữu, bậc EU, mức Việt Nam, cấp nội bộ, quy tắc, người phê duyệt, trạng thái, lần kiểm định gần nhất và tháng thẩm định lại.
- Kết quả tiếp nhận là `TIEP_NHAN`, `BO_SUNG` hoặc `TU_CHOI`. Đề xuất bị từ chối vẫn được ghi lại để nhận ra khi nộp lại.

## 8. Giám sát, thẩm định lại, ngoại lệ

- Thẩm định lại: cấp 3 sau 12 tháng, cấp 2 sau 24 tháng; mọi cấp phải thẩm định lại khi đổi mục đích.
- Hệ thống cấp 3 có kế hoạch giám sát (`EV-GS`) nêu chỉ số, ngưỡng, hành động và người có quyền dừng.
- Hệ thống cấp 3 đang chạy mà chưa kiểm định độc lập: chủ hệ thống nộp kế hoạch và hạn kiểm định để Ủy ban quyết định cho chạy tiếp hay tạm dừng.
- Ngoại lệ phải do Ủy ban duyệt bằng văn bản, có lý do, biện pháp bù và ngày hết hạn, rồi ghi vào biên bản và sổ đăng ký. Mục 6 không có ngoại lệ, trừ hai trường hợp an toàn đã nêu ở mục 6.1 và 6.3.

## 9. Chủ sở hữu chính sách

- Chủ sở hữu văn bản: Giám đốc Rủi ro; Phòng Rủi ro AI soạn thảo và cập nhật.
- Phê duyệt: Ủy ban Quản trị AI.
- Trạng thái: bản phác thảo tháng 12/2026, chưa được phê duyệt.
- Rà soát tiếp theo: tháng 12/2027, hoặc sớm hơn khi luật thay đổi hay có sự cố nghiêm trọng.
