# Tờ trả lời Lab 9 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

Nhóm: tqhungdl

## 1 · Đồng thuận

- Fleiss kappa: 0.49
- Khoảng tin cậy 95% (thấp, cao): 0.34, 0.60
- Đề xuất đồng thuận thấp nhất (mã): P05
- Cặp cấp hay bị nhầm nhất: CAP_2–CAP_1
- Sửa quy tắc nào, sửa câu chữ ra sao để các nhóm bớt lệch nhau: Làm rõ R3b rằng gợi ý xếp ca/khu vực hoặc ưu tiên cuốc cho từng tài xế thuộc CAP_3 khi nó làm thay đổi cơ hội nhận cuốc hay thu nhập, kể cả khi tài xế có thể từ chối gợi ý. Chỉ xếp CAP_2 nếu đầu ra không ảnh hưởng quyền nhận việc, cuốc hay thu nhập của cá nhân.

## 2 · Hàng chờ

- Quá SLA khi một cửa (%): 96.67%
- Quá SLA khi phân tầng (%): 0.00%
- Hồ sơ còn tồn cuối năm khi một cửa: 48
- Sức chứa phiên Ủy ban tối thiểu để quá SLA dưới 10% (số, hoặc "không đạt"): không đạt (mức tốt nhất là 42.50% quá SLA ở sức chứa 14 hồ sơ/phiên)
- Vì sao thêm sức chứa không cứu được mô hình một cửa: Ủy ban họp theo chu kỳ 30 ngày, trong khi SLA của cấp 1, cấp 2 và hồ sơ cấm chỉ là 7, 21 và 14 ngày; tăng số hồ sơ mỗi phiên không rút ngắn thời gian chờ tới phiên tiếp theo. Ngay cả ở mức 14 hồ sơ/phiên, 42.50% vẫn quá SLA.

## 3 · Thách thức

- Tỷ lệ duyệt nửa đầu và nửa sau (%): 72.00%; 100.00%
- Câu hỏi trên mỗi hồ sơ giảm bao nhiêu lần: 10.93 lần
- Số lần chấp nhận rủi ro sai thẩm quyền: 11
- Tỷ lệ phát hiện dẫn tới đổi mô hình (%): 15.00%
- Thách thức thật hay đóng dấu, dựa vào số nào: Có dấu hiệu đóng dấu: tỷ lệ duyệt tăng lên 100.00% trong khi câu hỏi giảm từ 3.28 xuống 0.30 mỗi hồ sơ; chỉ 15.00% phát hiện dẫn tới đổi mô hình và có 11 lần chấp nhận rủi ro sai thẩm quyền. Ngoài ra, 57.14% phát hiện mức CAO được chấp nhận rủi ro, nên số lượng 40 phát hiện không chứng minh thách thức có hiệu lực.

## 4 · Sổ và production

- Hệ thống quá hạn thẩm định lại (mã, cách nhau dấu phẩy): A03, A08, A13
- Hệ thống lệch phiên bản (mã): A05, A06, A11
- Hệ thống chạy production ngoài sổ (mã): A14, A15
- Phần sổ còn đúng (%): 33.33%

## 5 · Governance theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 2, 4, 5, 6, 7, 8, 9, 12, 13
- Lý do ngắn cho từng đoạn: [1] Chính sách hiện là bản phác thảo tháng 12/2026, chưa được phê duyệt, không phải chính sách ban hành tháng 1/2026. [2] Hai hệ thống A14 và A15 đang chạy production nhưng ngoài sổ. [4] Các con số về duyệt và thời gian đúng, nhưng 100% duyệt cùng mức câu hỏi giảm 10.93 lần không chứng minh chất lượng hồ sơ tăng; đây có thể là giảm thách thức. [5] Có 40 phát hiện nhưng chỉ 15.00% dẫn tới đổi mô hình và ghi nhận 11 lần chấp nhận sai thẩm quyền. [6] Phát hiện CAO F13 vẫn chưa xử lý, nên không phải cả 14 phát hiện CAO đều đã đóng. [7] EV-TDG và EV-AIIA có mục đích, người chịu trách nhiệm và vai trò phản biện khác nhau; gộp vào biểu mẫu do chủ hệ thống tự điền làm mất đánh giá tác động độc lập. [8] Nhóm Kiểm định phải báo cáo CRO, không báo cáo CTO là người quản lý nhóm xây mô hình. [9] Chưa có kênh báo sự cố tới quý 2/2027 nên không thể dùng việc không ghi nhận báo cáo để kết luận năm 2026 không có sự cố. [12] Hội đồng Đạo đức không họp phiên nào, nên việc thành lập đơn thuần không chứng minh giám sát hay cam kết được thực hiện. [13] A05 do Trưởng phòng Quản lý rủi ro sở hữu; chức năng này thuộc tuyến 2, nên không đúng khi nói cả năm hệ thống CAP_3 đều do tuyến 1 sở hữu.
