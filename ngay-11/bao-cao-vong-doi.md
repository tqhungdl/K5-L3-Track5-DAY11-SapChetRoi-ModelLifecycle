# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: 2.0, `2d8267ed` (sổ `ket-qua/so-mo-hinh.json`).
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: bước 2, `PHAT_TRIEN -> VAN_HANH` do `NHOM_PT` đề nghị; cổng từ chối vì nhảy qua `KIEM_DINH`, nhóm phát triển tự duyệt, thiếu `EV-GS` và `EV-CN`, không có ghi chú căn cứ. Lần thử được giữ trong lịch sử sổ.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: `UB_AI` duyệt bước 4, `KIEM_DINH -> VAN_HANH`, dựa trên `EV-KD;EV-GS;EV-CN`. Trước đó `CHU_HT` duyệt sang `KIEM_DINH` bằng `EV-DS;EV-CB;EV-MC`.

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: T4. PSI đầu vào đạt 1.29 so với ngưỡng dừng 0.25, tỷ lệ khớp giảm còn 0.57 so với ngưỡng dừng 0.60, và mức lệch tỷ lệ đề xuất duyệt đạt 0.32 so với ngưỡng dừng 0.12.
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): TD-03 ghi nhận Phòng Đào tạo chuyển sang bộ đề B mà chưa báo cho chủ mô hình. Điểm bài kiểm tra có PSI 1.29, cao nhất trong bốn đặc trưng. TD-04 ghi nhận việc quy đổi điểm đề B về thang đề A ở T5, khi PSI điểm bài kiểm tra giảm xuống 0.00 theo báo cáo.
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: Ứng viên nữ được mô hình đề xuất duyệt với tỷ lệ 0.47, so với 0.56 ở nam, tương ứng DI 0.83. Tỷ lệ có tối đa hai năm kinh nghiệm là 0.77 ở nữ và 0.20 ở nam. Thay đổi nguồn tuyển TD-05 là căn cứ để kiểm tra thêm tỷ lệ duyệt theo nhóm kinh nghiệm.

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): Không. PSI lớn nhất T5 là 0.18 và T6 là 0.17, cả hai do số năm kinh nghiệm (T6: 0.17); các đặc trưng khác dưới 0.02 ở cả hai tháng.
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: Nhật ký vận hành T6 dùng ngưỡng 0.58, trong khi ngưỡng được duyệt là 0.50 (TD-01). Nhật ký thay đổi không có dòng nào về ngưỡng ở T6 (không có thay đổi nào ghi trong tháng), nên đây là thay đổi ngưỡng không được duyệt.
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: 84 hồ sơ bị đề xuất khác đi (36 nữ, 48 nam); 44 hồ sơ nhân viên vẫn duyệt. Nữ chịu nhiều hơn: 36/268 (13.4%) so với nam 48/532 (9.0%); DI giới tính T6 là 0.62.
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: Đổi ngưỡng là thay đổi lớn nên phải do Chủ hệ thống đề xuất và UB_AI duyệt (RR_AI chỉ duyệt thay đổi nhỏ), rồi báo cho chủ mô hình. Phải ghi thành dòng loại NGUONG trong `nhat-ky-thay-doi.csv`, như TD-01 đã ghi ngưỡng 0.50.

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: …
- Ai được đảo một đề xuất của mô hình: …
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: …
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: …
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: …

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): …
- Ba việc phải làm, mỗi việc có người chịu và hạn: …

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: `THAY_DOI_KHONG_DUYET`, giống T6. Một máy chủ không nhận bản mã mới, trong khi thay đổi ngưỡng ở T6 cũng không có phê duyệt và không được ghi trong nhật ký thay đổi; cả hai phải được phát hiện qua vết thay đổi thay vì chỉ nhìn biểu đồ trôi.
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: 97 email “BNET rejects” trước 9:30. Theo [lệnh SEC, đoạn 19](https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf), email không được thiết kế thành cảnh báo hệ thống và nhân viên thường không xem khi nhận; Knight cũng thiếu quy trình dừng SMARS khi hoạt động bất thường (đoạn 21). Vì vậy tín hiệu không dẫn tới hành động dừng.
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): Gần 400.000 người nộp đơn ở New York; KHONG_VI_PHAM (báo cáo NYDFS 3/2021 không thấy vi phạm luật cho vay công bằng, cả đối xử khác biệt lẫn tác động khác biệt).
- SR 11-7: ba thành phần của thẩm định mô hình: Đánh giá tính hợp lý về khái niệm và bằng chứng phát triển, giám sát liên tục gồm kiểm tra quy trình và đối chiếu chuẩn, và phân tích kết quả thực tế. [SR 11-7, phụ lục, mục V](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf#page=11).
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: `TY_LE_KHOP` là chỉ số gần nhất trong lab vì so đề xuất với quyết định cuối của nhân viên. Chỉ số này đo mức đồng thuận và có thể chịu ảnh hưởng nếu nhân viên dựa vào đề xuất. Khi nhãn kết quả thực tế về muộn, cần chờ đủ thời gian quan sát rồi đối chiếu theo lứa hồ sơ để đánh giá hiệu năng. [SR 11-7, phụ lục, mục V.3](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf#page=13).
