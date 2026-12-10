# Ba sử dụng bị cấm cho chính sách AI của CaseCo · chu trình 2

> Mỗi mục trả lời ba câu: không được làm gì, vì sao, kiểm bằng cách nào. Gọi tên dữ liệu, quyết định hay hệ thống cụ thể của CaseCo.
> Xem ví dụ “chưa dùng được” và “dùng được” trong `du-lieu/khung-chinh-sach-ai.md`. Chạy `python3 scripts/kiem_cam.py`.

## Cấm 1

- Không được: Dùng AI suy luận cảm xúc, thái độ hay mức hài lòng của tài xế, nhân viên từ giọng nói, khuôn mặt hoặc dữ liệu sinh trắc, kể cả bản ghi âm cuộc gọi tổng đài. Ngoại lệ duy nhất: phát hiện buồn ngủ, mất tập trung vì an toàn, đã được Ủy ban Quản trị AI duyệt riêng.
- Vì sao: Giọng bực bội không cho biết tài xế lái hay phục vụ tốt đến đâu; chấm sai có thể làm họ mất cuốc và thu nhập mà không biết lý do. Tài xế gọi tổng đài để được hỗ trợ, không phải để bị chấm điểm. EU AI Act Điều 5 cũng cấm hành vi tương ứng.
- Kiểm bằng cách: Ở bước tiếp nhận, Phòng Rủi ro AI đọc mục đích và loại dữ liệu trên phiếu; phiếu có ghi âm, ảnh khuôn mặt hoặc sinh trắc phải nói rõ đầu ra của mô hình. Hằng quý, đối chiếu sổ đăng ký với danh sách tính năng đang bật của nhà cung cấp tổng đài để tìm chức năng chấm cảm xúc chưa khai báo.

## Cấm 2

- Không được: Đưa dân tộc, tôn giáo, quốc tịch hoặc biến thay thế cho chúng (quê quán, nơi sinh, họ) vào mô hình hay quy tắc dùng để quyết định về một người, như duyệt hồ sơ tài xế, nghi gian lận, thưởng hoặc khóa tài khoản.
- Vì sao: Các biến này khiến một nhóm người bị nghi ngờ vì họ là ai, không phải vì việc họ làm. Ở Hà Lan, cơ quan thuế dùng việc có hai quốc tịch làm dấu hiệu rủi ro, và hàng chục nghìn phụ huynh bị buộc tội gian lận sai.
- Kiểm bằng cách: Nhóm Kiểm định mô hình đối chiếu danh sách biến và datasheet với danh sách biến cấm trước khi ký báo cáo kiểm định, đồng thời kiểm tra biến nào có thể đoán ra các thuộc tính này. Hệ thống không qua kiểm định độc lập thì Phòng Rủi ro AI kiểm danh sách biến ở bước tiếp nhận.

## Cấm 3

- Không được: Dùng điểm hay đề xuất của mô hình (như DriverFast, SafeScore) để tự động từ chối hồ sơ ứng tuyển hoặc khóa tài khoản tài xế; quyết định chỉ có hiệu lực sau khi một nhân viên có quyền đảo kết quả đã xem hồ sơ và ghi lý do. Ngoại lệ duy nhất: tạm khóa tài khoản khi có nguy hiểm tức thời về an toàn, phải có người xem lại trong 24 giờ, quá hạn thì tự mở khóa.
- Vì sao: Người bị từ chối hay bị khóa nhầm mất cơ hội việc làm hoặc thu nhập ngay, trước khi kịp khiếu nại. DriverFast v2 đề xuất tự động từ chối khoảng 18% hồ sơ (điểm dưới 0,2) trong khi chưa có kênh khiếu nại cho ứng viên.
- Kiểm bằng cách: Ở bước tiếp nhận, Phòng Rủi ro AI đọc phiếu và ghi rõ đề xuất nào chưa có bước người duyệt; Ủy ban Quản trị AI không phê duyệt cho đến khi bổ sung. Hằng tháng, Phòng Rủi ro AI đối chiếu nhật ký quyết định: mọi lượt từ chối hoặc khóa phải có mã người duyệt, lý do và giờ duyệt trước giờ có hiệu lực; lượt tạm khóa vì an toàn phải có giờ xem lại trong 24 giờ; lượt nào thiếu là vi phạm, báo Ủy ban Quản trị AI.
