# Ghi chép Lab 9

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng ví dụ từ `ngay-09/tiep-nhan.csv` hoặc `ket-qua/so-dang-ky-lab.md`.

## Ba câu

- Đề xuất nào nhóm phân cấp khác nhau lúc đầu, và quy tắc nào giải quyết: T1 BonusFit là trường hợp dễ lệch cấp: có thể nhìn dữ liệu cá nhân và việc gửi mục tiêu qua app rồi xếp cấp 2, nhưng hệ thống cá nhân hóa thưởng, tác động trực tiếp tới thu nhập và thuộc bậc rủi ro cao của EU. R3a và R3b đều khớp nên quy tắc lấy cấp cao nhất, đưa T1 lên CAP_3; T2 TomTat vẫn ở CAP_2 vì không hỗ trợ quyết định việc làm hay thu nhập của một người.
- Nếu Ủy ban Quản trị AI chỉ có 30 phút mỗi tháng, sổ đăng ký và quy tắc phân cấp giúp Ủy ban thế nào: Sổ cho thấy ngay hồ sơ nào thuộc CAP_3 và cần quyết định của Ủy ban, như T1 BonusFit, trong khi T2 TomTat chuyển cho Trưởng phòng Rủi ro AI và T3 SacDien cho chủ hệ thống. Nhờ đó Ủy ban dành phiên ngắn cho quyết định rủi ro cao, kiểm tra bằng chứng còn thiếu và lịch thẩm định, thay vì đọc mọi đề xuất như nhau; T4 GiongNoi bị từ chối ở bước cấm nên không chiếm thời gian xét duyệt.
- Với BonusFit, bằng chứng nào khó có nhất, và vì sao: EV-KD và EV-CB khó có nhất vì cần người kiểm định độc lập kiểm tra mô hình tự xây, đồng thời đánh giá chênh lệch mục tiêu và tiền thưởng giữa các nhóm tài xế ở Việt Nam và Ba Lan. Hệ thống gửi mục tiêu riêng hằng tuần mà không có người duyệt từng mức, nên chỉ có chỉ số chính xác tổng thể là chưa đủ để chứng minh mục tiêu công bằng, an toàn và không gây bất lợi cho một nhóm.

## Nguồn đã kiểm lại

- `du-lieu/de-xuat-tiep-nhan.md`: mục đích, dữ liệu, người bị ảnh hưởng, quy mô 42.000 tài xế ở Việt Nam và việc mở dịch vụ ở Ba Lan của T1; thông tin các đề xuất T2–T4.
- `du-lieu/quy-tac-phan-cap.md`: định nghĩa R0–R3c, cấp phê duyệt, bằng chứng tối thiểu và ý nghĩa của `TIEP_NHAN`.
- `du-lieu/bang-chung.csv`: tên và vai trò của EV-KD, EV-CB, EV-DPIA cùng các bằng chứng khác.
- `du-lieu/tom-tat-danh-gia-tac-dong.md`: nội dung đánh giá tác động AI và phần cần bổ sung so với DPIA.
- `ngay-09/tiep-nhan.csv` và `ket-qua/so-dang-ky-lab.md`: cấp, quy tắc, người phê duyệt và kết quả tiếp nhận T1–T4.
- Chưa tìm thấy `ngay-06/dpia.md` trong checkout này; vì vậy phần căn cứ xử lý và biện pháp đã được DPO duyệt chưa thể đối chiếu từ DPIA gốc.
