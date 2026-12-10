# Đánh giá tác động · A11 FaceCheck · capstone

> Chọn A11 làm hệ thống đánh giá sâu: sổ xếp CAP_3 theo R3c (sinh trắc), R3b (tác động tới quyền làm việc/thu nhập) và R2a; A08 và A10 cũng là CAP_3 và cần được Ủy ban theo dõi riêng. Bản DPIA Ngày 6 không có trong checkout hiện tại, nên các trường dữ liệu, căn cứ xử lý, thời hạn lưu, luồng truyền và biện pháp đã được DPO duyệt phải được đối chiếu với bản gốc trước Checkpoint 2.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: FaceCheck đối chiếu khuôn mặt tài xế với ảnh hồ sơ trước ca làm và trả kết quả xác thực. Đây là đối sánh 1:1; kết quả có thể ảnh hưởng việc tài xế được bắt đầu ca hay không.
- Ai dùng kết quả, có người duyệt trước không: Hệ thống dùng kết quả xác thực tại bước vào ca; danh mục ghi Trưởng nhóm Vận hành tài xế có thể mở khóa thủ công khi cần. Hồ sơ hiện không nêu SLA mở khóa, quy trình thay thế khi mô hình lỗi, hoặc liệu kết quả sai có tự động chặn ca hay không.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Tài xế phải xác thực trước ca tại CaseCo. Số tài xế và phạm vi địa lý sử dụng chưa có trong danh mục; chủ hệ thống cần xác nhận quy mô, tần suất quét và nhóm không thể dùng FaceCheck.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): Danh mục ghi đầu vào là ảnh khuôn mặt và ảnh hồ sơ; mục đích là đối chiếu 1:1 trước ca. Sổ đăng ký xếp A11 CAP_3 và có R2c, nên hồ sơ cần làm rõ cả việc dùng nhà cung cấp ngoài; dữ liệu về nhà cung cấp, nơi xử lý, căn cứ, thời hạn lưu, luồng truyền và biện pháp bảo vệ đã duyệt không có trong checkout này.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: Tỷ lệ tài xế bị từ chối xác thực sai, khác biệt theo nhóm và điều kiện chụp; hậu quả mất ca/thu nhập; thời gian mở khóa thủ công; khả năng giả mạo; và rủi ro khi hệ thống hoặc nhà cung cấp đổi phiên bản, mục đích hay nơi xử lý. Đối chiếu DPIA Ngày 6 với việc vận hành hiện tại và cập nhật đánh giá nếu phạm vi hoặc luồng dữ liệu đã đổi; không suy đoán nội dung DPIA còn thiếu.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---:|---:|---|
| Đối sánh sai từ chối tài xế thật, làm lỡ ca và mất thu nhập; việc mở khóa thủ công chậm có thể kéo dài tác động. | Tài xế có ảnh chụp kém, thiết bị hoặc điều kiện ánh sáng không phù hợp, hay kết quả bị lỗi. | 3 | 2 | MOT_PHAN |
| Tỷ lệ từ chối sai cao hơn ở một số nhóm hoặc điều kiện chụp khiến họ thường xuyên bị kiểm tra thêm, chậm vào ca hoặc bị nghi ngờ gian lận. | Tài xế thuộc nhóm ít được đại diện trong dữ liệu kiểm định hoặc dùng thiết bị/điều kiện chụp khác. | 3 | 2 | MOT_PHAN |
| Đối sánh nhầm hoặc bị giả mạo xác nhận sai người, tạo cơ hội chiếm tài khoản hoặc thực hiện chuyến dưới danh tính tài xế khác. | Tài xế bị mạo danh, khách hàng và người chịu ảnh hưởng từ chuyến đi. | 3 | 2 | MOT_PHAN |
| Ảnh khuôn mặt hoặc mẫu sinh trắc bị lộ, lưu quá lâu hoặc tái sử dụng ngoài mục đích xác thực; dữ liệu sinh trắc khó thay thế sau khi bị lộ. | Tài xế có ảnh hoặc mẫu sinh trắc được xử lý. | 3 | 2 | KHONG |

## 4. Quyền và lợi ích bị chạm tới

- Quyền riêng tư và kiểm soát dữ liệu sinh trắc; cơ hội làm việc và thu nhập; được đối xử bình đẳng; được biết lý do, khiếu nại và yêu cầu con người xem lại kết quả; an toàn của tài xế, khách hàng và người đi đường. Xác thực có ích cho an toàn tài khoản nhưng không nên khiến một lỗi đối sánh tự động tước mất ca làm.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Từ chối sai làm lỡ ca | Không dùng một lần đối sánh thất bại làm căn cứ duy nhất để cấm vào ca, phạt hay khóa tài khoản; cung cấp xác minh thủ công/không sinh trắc trước giờ bắt đầu ca, có SLA mở khóa và ghi nhận lý do. | Giám đốc Vận hành tài xế |
| Chênh lệch tỷ lệ sai giữa nhóm hoặc điều kiện | Kiểm định độc lập trước khi tiếp tục dùng, đo tỷ lệ từ chối sai và chấp nhận sai theo nhóm phù hợp, thiết bị và điều kiện chụp; đặt ngưỡng dừng và yêu cầu sửa trước khi tiếp tục nếu có chênh lệch đáng kể. | Nhóm Kiểm định mô hình; Giám đốc Vận hành tài xế |
| Đối sánh nhầm hoặc giả mạo | Kiểm tra phương thức chống giả mạo và độ tin cậy; kết hợp bước xác minh độc lập khi có dấu hiệu rủi ro; rà nhật ký mở khóa và sự cố, không để hệ thống tự tạo chế tài dựa trên một kết quả đơn lẻ. | Giám đốc Vận hành tài xế |
| Lộ hoặc dùng lại dữ liệu sinh trắc | Thu thập và lưu tối thiểu; giới hạn người truy cập; mã hóa khi lưu và truyền; cấm nhà cung cấp dùng lại dữ liệu; xác định nơi xử lý, thời hạn xóa và bằng chứng xóa trong DPIA/hợp đồng; DPO rà luồng dữ liệu và sự cố. | DPO; Giám đốc Vận hành tài xế |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Rủi ro riêng tư và tác động tới thu nhập vẫn cao vì hệ thống xử lý sinh trắc và đặt ở điểm kiểm soát trước ca. Chưa có con số quy mô, kết quả kiểm định độc lập, tỷ lệ mở khóa hoặc DPIA gốc trong checkout để chứng minh các biện pháp đang hoạt động hiệu quả.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN — chỉ tiếp tục sau khi DPO đối chiếu/cập nhật DPIA, Nhóm Kiểm định mô hình kiểm tra độc lập, nhà cung cấp xác nhận nơi xử lý và xóa dữ liệu, và chủ hệ thống bảo đảm có cách xác minh thủ công kịp thời, không làm mất ca khi mô hình không chắc chắn. Trong thời gian chờ, không dùng FaceCheck làm cổng duy nhất để từ chối tài xế vào ca.
- Điều kiện hoặc lý do: A11 được xếp CAP_3 theo R3c và R3b trong sổ nội bộ, dù bảng xếp loại pháp lý ghi mức EU tối thiểu và Việt Nam thấp. Đây là đánh giá tác động quản trị nội bộ; trước khi phê duyệt, Ủy ban cần xem đủ EV-DPIA, EV-AIIA, EV-KD, EV-GS, EV-CN, EV-PC và EV-NCC nếu nhà cung cấp ngoài tham gia.

## Nguồn nội bộ đã đối chiếu

- `capstone/khung-ai/danh-muc-ai.csv`: mục đích, người bị ảnh hưởng, ảnh đầu vào, quyết định và người can thiệp của A11.
- `capstone/khung-ai/so-dang-ky-ai.csv`: cấp nội bộ, quy tắc, trạng thái kiểm định và chủ sở hữu của A11.
- `capstone/khung-ai/xep-loai-rui-ro.csv`: bậc EU, mức Việt Nam và nghĩa vụ được ghi trong hồ sơ của A11.
- `du-lieu/quy-tac-phan-cap.md` và `du-lieu/bang-chung.csv`: quy tắc phân cấp, người phê duyệt và bằng chứng cần có cho cấp 3.
- `du-lieu/tom-tat-danh-gia-tac-dong.md`: cấu trúc đánh giá AI và phần cần bổ sung ngoài DPIA.
- `ngay-06/dpia.md` không có trong checkout này; cần đối chiếu bản DPIA đã duyệt của nhóm trước khi nộp bản cuối.
