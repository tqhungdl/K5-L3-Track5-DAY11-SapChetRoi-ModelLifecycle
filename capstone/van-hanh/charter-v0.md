# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–10 từ fork Ngày 10. Ngày 11 điền mục "Vòng đời mô hình". Các mục khác để nguyên dòng "Điền ở Ngày …".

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

Điền ở Ngày 9.

> Thay dòng "Điền ở Ngày 9." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Ủy ban Quản trị AI: ai chủ trì, thành viên, nhịp họp, và cách nối với Hội đồng quản trị dữ liệu (Ngày 2): <...>
> - Ba tuyến cho AI: ai ở tuyến 1, 2, 3, và người kiểm định báo cáo cho ai: <link ngay-09/ba-tuyen.csv>
> - Chính sách AI (bản phác thảo) và ba sử dụng bị cấm quan trọng nhất: <link capstone/khung-ai/chinh-sach-ai.md>
> - Sổ đăng ký AI: số hệ thống theo từng cấp nội bộ, ai giữ sổ, nhịp cập nhật: <link capstone/khung-ai/so-dang-ky-ai.csv>
> - Quy trình tiếp nhận: cấp nào ai phê duyệt, cần bằng chứng gì: <...>
> - Hệ thống sẽ làm đánh giá tác động trước Checkpoint 2, và phần nào dùng lại từ DPIA Ngày 6: <link capstone/khung-ai/danh-gia-tac-dong.md>

## Công bằng và minh bạch của mô hình

Điền ở Ngày 10.

> Thay dòng "Điền ở Ngày 10." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Chỉ số công bằng chính và ngưỡng cho hệ thống ra quyết định về người (tuyển dụng, thưởng, khóa tài khoản), và vì sao: <...>
> - Thuộc tính được đo công bằng, và dữ liệu để đo được giữ ở đâu, ai được xem: <...>
> - Ai chạy kiểm định công bằng, bao lâu một lần, kết quả gửi cho ai: <link ngay-10/kiem-dinh.md>
> - Thư từ chối và kênh khiếu nại: ai viết, ai trả lời, trong bao lâu: <...>
> - Model card: ai sở hữu, cập nhật khi nào: <link capstone/khung-ai/model-card.md>

## Vòng đời mô hình

- **Cổng phê duyệt:** G1 do Phòng Rủi ro AI ký; G2 do Chủ dữ liệu ký và DPO đồng duyệt khi có dữ liệu cá nhân; G3 do Nhóm Kiểm định độc lập ký; G4 do Ủy ban Quản trị AI duyệt triển khai; G5 do Phòng Rủi ro AI rà soát và trình Ủy ban quyết định sau triển khai. Chủ sở hữu, bằng chứng và nhịp kiểm soát được ghi trong `capstone/khung-ai/ma-tran-kiem-soat.csv`.
- **Sổ và nhật ký:** Chủ hệ thống chịu trách nhiệm lưu sổ mô hình, nhật ký quyết định và nhật ký thay đổi; Nhóm phát triển ghi phiên bản/mã băm, Phòng Rủi ro AI kiểm tra. Giữ nhật ký quyết định 5 năm từ ngày quyết định và sổ/nhật ký thay đổi 5 năm sau khi phiên bản ngừng dùng; lệnh giữ hồ sơ tạm dừng việc xóa. Nhân viên tuyển dụng và Chủ hệ thống xem hồ sơ cần xử lý; Rủi ro AI và Kiểm định xem bản cần thiết để rà soát; Kiểm toán nội bộ chỉ đọc; DPO truy cập khi xử lý yêu cầu dữ liệu cá nhân.
- **Giám sát:** Theo dõi hằng tháng và sau mỗi thay đổi: PSI đầu vào cảnh báo 0.10/dừng 0.25; tỷ lệ khớp cảnh báo 0.68/dừng 0.60; DI giới tính cảnh báo 0.85/dừng 0.80; lệch tỷ lệ đề xuất duyệt cảnh báo 0.06/dừng 0.12. Cảnh báo gửi Chủ hệ thống và Phòng Rủi ro AI; ngưỡng dừng kích hoạt chuyển sang xét thủ công và báo Ủy ban.
- **Con người:** Nhân viên tuyển dụng xem từng đề xuất, có quyền đảo quyết định và ghi lý do. Chủ hệ thống tạm dừng trong tối đa 2 giờ làm việc từ khi nhận cảnh báo dừng; Phòng Rủi ro AI có quyền yêu cầu dừng ngay, còn Ủy ban quyết định khôi phục hoặc ngừng dùng.
- **Thay đổi và kết thúc vòng đời:** Thay mô hình, mã/đặc trưng, ngưỡng hoặc nguồn dữ liệu phải có người đề xuất, được ghi vào nhật ký và qua cổng phù hợp trước khi chạy; thay đổi lớn cần kiểm định độc lập và Ủy ban duyệt lại triển khai. Chỉ huấn luyện lại khi đã xác định nguyên nhân và có nhãn kết quả đại diện; mọi phiên bản mới đi qua G2, G3, G4. Ngừng dùng nếu mục đích không còn phù hợp, dữ liệu không còn được phép dùng, hoặc chỉ số vẫn chạm ngưỡng dừng sau khắc phục và mô hình không đạt kiểm định lại.

> Thay dòng "Điền ở Ngày 11." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Các cổng phê duyệt của hệ thống cấp 3, ai ký từng cổng: <link capstone/khung-ai/ma-tran-kiem-soat.csv>
> - Sổ đăng ký mô hình, nhật ký quyết định, nhật ký thay đổi: ai giữ, giữ bao lâu, ai được xem: <...>
> - Bốn chỉ số giám sát, ngưỡng cảnh báo và ngưỡng dừng, ai nhận cảnh báo: <...>
> - Ai được đảo một quyết định, ai được dừng mô hình, trong bao lâu: <...>
> - Thay đổi nào phải qua lại cổng (mô hình, ngưỡng, dữ liệu nguồn), và tiêu chí huấn luyện lại, ngừng dùng: <...>
