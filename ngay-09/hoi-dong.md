# Ủy ban Quản trị AI · DriverFast v2 · chu trình 3

> Đọc `du-lieu/ho-so-hoi-dong.md`. Quyết định là `DUYET`, `TU_CHOI` hoặc `TRA_LAI`. Mã bằng chứng lấy trong `du-lieu/bang-chung.csv`, cách nhau bằng `;`.
> Chạy `python3 scripts/kiem_hoi_dong.py`.

- Quyết định: TRA_LAI
- Bằng chứng còn thiếu: EV-KD;EV-AIIA;EV-CN;EV-GS;EV-PC;EV-DPIA;EV-DS;EV-MC;EV-CB
- Lý do 1: Nhóm phát triển tự viết báo cáo AUC 0,81 trên dữ liệu Việt Nam. Hồ sơ thiếu kiểm định độc lập và bằng chứng mô hình phù hợp với ứng viên Ba Lan. Kiểm định công bằng hiện mới xét giới tính.
- Lý do 2: Hồ sơ dự kiến tự động từ chối khoảng 18% ứng viên mà thiếu người có quyền đảo quyết định và kênh khiếu nại. DPIA của v1 chưa bao quát cơ chế từ chối tự động và phạm vi Ba Lan.
- Việc phải làm hoặc điều kiện: Đề xuất hạn nộp lại 15/02/2027 để Ủy ban xét trước mốc mở dịch vụ tháng 3. Chủ hệ thống nộp đánh giá tác động, DPIA cập nhật để DPO rà soát, thiết kế người duyệt trước khi từ chối, kênh khiếu nại và kế hoạch giám sát có ngưỡng dừng. Nhóm phát triển cập nhật datasheet, model card và kiểm định công bằng có xét tuổi. Nhóm Kiểm định ký báo cáo độc lập sau khi kiểm thử phương án mới. Pháp chế xác nhận các nghĩa vụ tại Ba Lan. Chỉ trình lại thiết kế có người duyệt trước khi từ chối và có đủ bằng chứng.
