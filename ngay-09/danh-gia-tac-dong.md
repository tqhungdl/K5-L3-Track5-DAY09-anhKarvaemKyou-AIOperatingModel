# Đánh giá tác động · T1 BonusFit · Lab 9 bước 5

> Đánh giá dựa trên phiếu tiếp nhận T1 và tài liệu hướng dẫn trong repo. Bản DPIA Ngày 6 không có trong checkout hiện tại; phần căn cứ xử lý và biện pháp dữ liệu cần được đối chiếu với bản DPIA đã duyệt trước khi Ủy ban quyết định.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: Dự đoán độ nhạy của từng tài xế với tiền thưởng, rồi đặt mục tiêu số chuyến và mức thưởng tuần riêng. Mục tiêu được gửi thẳng vào ứng dụng vào mỗi thứ Hai; không có người duyệt từng mức.
- Ai dùng kết quả, có người duyệt trước không: Hệ thống thưởng dùng kết quả để tạo mục tiêu và mức thưởng; không có duyệt thủ công trước khi gửi. Chủ hệ thống là Giám đốc Vận hành tài xế.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Khoảng 42.000 tài xế ở Việt Nam và tài xế tại Ba Lan khi CaseCo mở dịch vụ ở đó. Số tài xế ở Ba Lan chưa được nêu trong phiếu.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): Phiếu T1 ghi hệ thống dùng lịch sử chuyến, thu nhập theo tuần, giờ trực tuyến và tỷ lệ nhận cuốc; có dữ liệu cá nhân, không có dữ liệu sinh trắc. Đây là thông tin trên phiếu tiếp nhận, chưa xác nhận được nội dung DPIA, căn cứ xử lý, luồng truyền, thời hạn lưu hay biện pháp bảo vệ đã được DPO duyệt.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: DPIA cần bổ sung hoặc đối chiếu với mục đích mới là dự đoán độ nhạy thưởng và đặt mục tiêu cá nhân hóa, quy mô Việt Nam/Ba Lan, việc gửi quyết định tự động vào app, khả năng tài xế hiểu và phản đối mục tiêu, tác động tới thu nhập và an toàn lao động. Bản DPIA Ngày 6 không có trong repo hiện tại; cần đưa bản đã duyệt vào hồ sơ và để DPO xác nhận trước khi phê duyệt triển khai.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---:|---:|---|
| Dự đoán sai độ nhạy thưởng khiến một số tài xế nhận mục tiêu khó đạt hoặc mức thưởng thấp hơn dù công sức tương đương; ảnh hưởng cơ hội kiếm thu nhập. | Tài xế được cá nhân hóa mục tiêu, nhất là người có giờ làm hoặc khả năng nhận cuốc hạn chế. | 3 | 2 | MOT_PHAN |
| Mục tiêu chuyến quá cao khuyến khích nhận thêm cuốc hoặc làm quá giờ, làm tăng mệt mỏi và nguy cơ mất an toàn. | Tài xế; người đi đường và khách hàng có thể chịu ảnh hưởng gián tiếp. | 3 | 2 | MOT_PHAN |
| Không có người xem trước và cơ chế phản đối rõ ràng khiến tài xế khó biết vì sao mục tiêu thay đổi hoặc sửa kết quả sai; mất cơ hội thu nhập trong tuần đó. | Tài xế không hiểu hoặc không thể đạt mục tiêu do hoàn cảnh cá nhân hay lỗi dữ liệu. | 2 | 3 | MOT_PHAN |
| Hồ sơ chuyến đi, thu nhập, giờ trực tuyến và tỷ lệ nhận cuốc bị truy cập hoặc dùng ngoài mục đích thưởng, gây lộ thông tin và giám sát hành vi. | Tài xế có dữ liệu trong hệ thống. | 3 | 2 | KHONG |

## 4. Quyền và lợi ích bị chạm tới

- Cơ hội thu nhập công bằng; điều kiện làm việc và an toàn; quyền được biết, hiểu và phản đối quyết định ảnh hưởng đến mình; quyền riêng tư và kiểm soát dữ liệu cá nhân. Kết quả đúng về mặt dự báo vẫn có thể gây hại nếu mục tiêu thưởng tạo áp lực làm việc không an toàn.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Chênh lệch cơ hội nhận thưởng hoặc mục tiêu khó đạt | Trước khi chạy, kiểm định độc lập độ chính xác và phân bố mục tiêu/mức thưởng theo nhóm, khu vực và mức độ linh hoạt giờ làm; điều tra chênh lệch không giải thích được, đặt giới hạn thay đổi và rà soát định kỳ. Không dùng thuộc tính nhạy cảm làm biến quyết định. | Giám đốc Vận hành tài xế; Nhóm Kiểm định mô hình |
| Áp lực làm việc quá giờ, tăng rủi ro an toàn | Đặt trần mục tiêu theo giới hạn an toàn và thời gian làm việc; không để mô hình thưởng lấn át quy tắc an toàn; theo dõi giờ trực tuyến, dấu hiệu làm việc quá mức và sự cố, với ngưỡng dừng do chủ hệ thống phê duyệt. | Giám đốc Vận hành tài xế |
| Không giải thích được hoặc không sửa được mục tiêu sai | Hiển thị lý do và dữ liệu chính ảnh hưởng đến mục tiêu; cho tài xế yêu cầu xem xét bởi nhân viên có quyền sửa kết quả trong tuần thưởng hiện tại; lưu lý do và thời gian xử lý khiếu nại. | Giám đốc Vận hành tài xế |
| Lộ hoặc dùng sai dữ liệu cá nhân | Chỉ giữ trường dữ liệu cần thiết; giới hạn quyền truy cập theo vai trò; mã hóa khi lưu/truyền; đặt thời hạn xóa và nhật ký truy cập; cấm dùng dữ liệu cho mục đích khác nếu chưa đánh giá và duyệt lại. Chốt căn cứ xử lý, luồng dữ liệu và thời hạn với DPO theo DPIA đã duyệt. | DPO và Giám đốc Vận hành tài xế |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Vẫn còn rủi ro chênh lệch thu nhập và áp lực làm việc vì hệ thống tự gửi mục tiêu cá nhân hóa mỗi tuần. Mức độ còn lại chưa thể xác nhận nếu thiếu kết quả kiểm định độc lập, đánh giá công bằng và DPIA đầy đủ.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN — tiếp nhận T1 vào quy trình phê duyệt cấp 3, chưa cho triển khai chỉ dựa trên phiếu tiếp nhận. Chỉ trình Ủy ban Quản trị AI sau khi có DPIA được DPO duyệt, kiểm định độc lập, kiểm định công bằng, thiết kế giám sát con người, cơ chế khiếu nại và ngưỡng dừng.
- Điều kiện hoặc lý do: T1 khớp R3a và R3b, ảnh hưởng thu nhập của khoảng 42.000 tài xế tại Việt Nam và hoạt động dự kiến ở EU; mức thưởng gửi tự động, không có người duyệt từng mức. Theo quy tắc phân cấp, `TIEP_NHAN` chỉ đưa hồ sơ vào đường phê duyệt, không đồng nghĩa được phép vận hành.
