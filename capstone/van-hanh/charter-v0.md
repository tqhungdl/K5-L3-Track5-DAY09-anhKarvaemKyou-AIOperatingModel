# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–8 từ fork Ngày 8. Ngày 9 điền mục "Bộ máy quản trị AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

Điền ở Ngày 7.

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>

## Tuân thủ pháp luật về AI

Điền ở Ngày 8.

> Thay dòng "Điền ở Ngày 8." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Thị trường CaseCo hoạt động và luật về AI áp dụng ở mỗi nơi (Luật 134/2025; EU AI Act nếu có hệ thống dùng ở EU): <...>
> - Số hệ thống rủi ro cao theo từng luật, và hệ thống nào hai luật xếp khác nhau: <link capstone/khung-ai/xep-loai-rui-ro.csv>
> - Ai trong CaseCo tự phân loại hệ thống trước khi đưa vào sử dụng, và ai ký hồ sơ phân loại: <...>
> - Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành (ví dụ trước 2/12/2027 cho hệ thống thuộc Phụ lục III): <...>
> - Khung quản lý dùng để tổ chức việc tuân thủ (NIST AI RMF, ISO/IEC 42001) và lý do chọn: <...>

## Bộ máy quản trị AI

- **Ủy ban Quản trị AI:** Giám đốc Rủi ro chủ trì; Giám đốc Pháp chế, DPO, Giám đốc Công nghệ và giám đốc nghiệp vụ của hệ thống đang xét tham gia. Đề xuất họp hằng tháng để xét hệ thống cấp 3 và thay đổi chính sách; họp bất thường khi có sự cố hoặc thay đổi mục đích lớn. Ủy ban dùng chung danh mục hệ thống, chủ sở hữu và hồ sơ dữ liệu với Hội đồng quản trị dữ liệu; quyết định về dữ liệu cần thiết được chuyển sang Hội đồng này, còn quyết định phát hành AI cấp 3 thuộc Ủy ban Quản trị AI. Biên bản ghi người tham gia, ý kiến phản biện, điều kiện và người chịu trách nhiệm.
- **Ba tuyến:** Tuyến 1 gồm giám đốc nghiệp vụ sở hữu hệ thống và Nhóm Khoa học dữ liệu thực hiện phát triển; giám đốc nghiệp vụ chịu trách nhiệm cuối về cách dùng kết quả. Tuyến 2 gồm Phòng Rủi ro AI, Nhóm Kiểm định mô hình và DPO. Nhóm Kiểm định báo cáo cho Giám đốc Rủi ro, tách khỏi Giám đốc Công nghệ quản lý nhóm xây. Tuyến 3 là Kiểm toán nội bộ, báo cáo Ủy ban Kiểm toán thuộc HĐQT; Ủy ban Kiểm toán thuộc cấp quản trị chứ không thuộc một trong ba tuyến. Chi tiết tại [bảng ba tuyến](../../ngay-09/ba-tuyen.csv).
- **Chính sách AI:** Bản phác thảo do Ban 2 phụ trách tại [chính sách AI](../khung-ai/chinh-sach-ai.md); Ban 1 đã đọc chéo với bảng ba tuyến và quy tắc tiếp nhận. Ba sử dụng bị cấm quan trọng nhất là: không suy luận cảm xúc tài xế từ giọng nói hoặc khuôn mặt để chấm thái độ (CM1); không đưa dân tộc, tôn giáo, quốc tịch hoặc biến thay thế vào quyết định về một người (CM2); không tự động từ chối hồ sơ ứng tuyển hoặc khóa tài khoản tài xế khi chưa có người có quyền đảo kết quả xem lại, trừ tạm khóa vì an toàn được xem lại trong 24 giờ (mục được thêm ngoài CM1–CM5). CM3, CM4, CM5 vẫn nằm trong mục 6 của chính sách. Lý do và cách kiểm từng mục: [ba sử dụng bị cấm](../../ngay-09/cam-su-dung.md). Điểm cần thống nhất trước khi dùng chính sách để tiếp nhận: [quy tắc hiện hành](../../du-lieu/quy-tac-phan-cap.md) chỉ gán `CAM/R0` cho CM1–CM5, nên mục cấm bổ sung chưa có mã sàng lọc tương ứng. Không tự gán `R0` cho mục bổ sung khi điền phiếu Lab 9; nhóm cần thống nhất cách cập nhật chính sách và quy trình tiếp nhận sau bài lab.
- **Sổ đăng ký AI:** [Sổ đăng ký](../khung-ai/so-dang-ky-ai.csv) có bảy hệ thống từ danh mục tham khảo, gồm 3 hệ thống cấp 2 và 4 hệ thống cấp 3. Phòng Rủi ro AI cập nhật sổ khi nhận đề xuất hoặc đổi mục đích và rà hằng tháng trước phiên họp Ủy ban. Sổ mô tả các mục đích trong danh mục Ngày 7; A10 là DriverFast đang dùng để hỗ trợ tuyển dụng, còn đề xuất thay đổi v2 được xét riêng. Mã CHUA thể hiện chưa có tháng kiểm định độc lập được xác nhận trong hồ sơ capstone. Lịch trong sổ là mốc kế hoạch. Chủ sở hữu A05, A08, A10 và A11 cần trình kế hoạch kiểm định ở kỳ xét tháng 01/2027 để Ủy ban quyết định việc vận hành tiếp. A05 giao cho Giám đốc Vận hành tài xế vì kết quả ảnh hưởng tiền cuốc của tài xế; Phòng Rủi ro AI giữ vai trò phản biện. Dữ liệu kiểm toán phần B được dùng để nhận diện nhà cung cấp của A06 và A11.
- **Tiếp nhận và phê duyệt:** Phòng Rủi ro AI nhận mọi hệ thống mới hoặc thay đổi mục đích, sàng lọc cấm trước rồi xét quy tắc R3, R2, R1 từ cao xuống thấp. Đề xuất bị cấm do Trưởng phòng Rủi ro AI ghi nhận từ chối trên phiếu `EV-HS`. Cấp 1 do chủ hệ thống duyệt dựa trên `EV-HS`, `EV-TDG`. Cấp 2 do Trưởng phòng Rủi ro AI duyệt dựa trên `EV-HS`, `EV-TDG`, bổ sung `EV-DPIA`, `EV-MB`, `EV-NCC` khi có dữ liệu cá nhân, nội dung hiển thị cho người dùng hoặc nhà cung cấp ngoài; DPO đồng duyệt khi có dữ liệu cá nhân. Cấp 3 do Ủy ban Quản trị AI duyệt sau báo cáo kiểm định độc lập `EV-KD`, cùng `EV-HS`, `EV-AIIA`, `EV-DS`, `EV-MC`, `EV-GS`, `EV-CN`, `EV-PC`; thêm `EV-DPIA` hoặc `EV-NCC` khi tương ứng. Người kiểm định chỉ ký báo cáo, không phê duyệt; chủ hệ thống không tự duyệt cấp 2 hay 3.
- **Đánh giá tác động trước Checkpoint 2:** Ban 4 chọn hệ thống rủi ro cao nhất sau khi sổ được xếp cấp và hoàn thành [đánh giá tác động](../khung-ai/danh-gia-tac-dong.md). Phần luồng dữ liệu, căn cứ xử lý và biện pháp bảo vệ dữ liệu được kiểm lại từ DPIA Ngày 6; phần đánh giá AI bổ sung người chịu tác động, quyết định do hệ thống hỗ trợ hoặc tự động đưa ra, tác hại, khả năng đảo ngược, biện pháp và rủi ro còn lại. Không coi DPIA cũ là đủ khi mục đích hoặc thị trường sử dụng đã thay đổi.
