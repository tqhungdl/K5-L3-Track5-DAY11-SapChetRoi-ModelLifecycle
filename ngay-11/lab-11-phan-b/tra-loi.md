# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Mẫu tháng t và tập kiểm định có cùng phân phối trên bốn đặc trưng; PSI lớn nhất chỉ do lấy mẫu | Ít nhất một đặc trưng đổi phân phối, khiến PSI lớn nhất tăng | 0,01 | Một phía, phía tăng |
| Đặc trưng × tháng | Phân phối của đặc trưng trong tháng giống lúc kiểm định ở từng ô | Phân phối của đặc trưng trong tháng khác lúc kiểm định ở ít nhất một ô | 0,05; hiệu chỉnh 24 phép kiểm | Hai phía |
| Tỷ lệ duyệt theo thời gian | Xác suất mô hình đề xuất duyệt ổn định ở mức T1–T2 | Xác suất đề xuất duyệt tăng hoặc giảm theo thời gian | 0,05; CUSUM k = 0,5 và h = 5 | Hai phía |
| DI giới tính tháng t | DI không thấp hơn mức kiểm định 0,91 | DI thấp hơn mức kiểm định 0,91 | 0,05 | Một phía, phía giảm |

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: 0.019 (`ket-qua/phan-b-psi-null.md`, 2.000 mẫu bootstrap, n = 800).
- Các tháng bác bỏ H0 ở α đã đăng ký: T3, T4, T5, T6 (đều p bootstrap = 0.0005 < 0,01); T1 = 0.1059 và T2 = 0.3018 không bác bỏ.
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: lỏng nếu mục tiêu là phát hiện khác biệt thống kê, vì 0,10 cao hơn nhiều so với phân vị 99 của PSI lớn nhất là 0.019; ngưỡng kinh nghiệm không điều chỉnh theo cỡ mẫu. Cần báo cả PSI để thấy độ lớn thực tế, không chỉ p-value.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Có, p99 của từng đặc trưng lần lượt là 0.017, 0.014, 0.017, 0.012 ở cả hai cách. Bootstrap giữ cố định 977 hồ sơ gốc và chỉ lấy mẫu lại 800 hồ sơ tháng; hệ số 1/M + 1/N chỉ dùng khi cả hai tập đều là mẫu ngẫu nhiên.
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: Không. Với 2.000 lần lặp, 0.0005 là sàn độ phân giải p; PSI T4 = 1.286 lớn hơn nhiều so với T6 = 0.173. p-value đo độ khó giải thích bằng nhiễu dưới H0, không đo mức tác động.

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: 6 / 5 / 5
- Ô bị loại sau hiệu chỉnh: T5 Loại xe
- Vì sao ô đó nhiều khả năng là báo động sai: p = 3.06e-02 chỉ vừa dưới α = 0.05, không qua ngưỡng Bonferroni 0.00208. Với 24 phép kiểm, kỳ vọng 1.2 báo sai nếu không hiệu chỉnh, và PSI của Loại xe T5 chỉ 0.02. Nhật ký thay đổi không có thay đổi nào liên quan loại xe.

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107
- Báo động không nối được với thay đổi nào trong nhật ký: Báo động phía giảm ở T2 (Q01503, bắt đầu Q01494); nhật ký thay đổi chưa có dòng nào trước T3 ngoài TD-01 ở T0.
- Giải thích bằng ARL0: Với ARL0 khoảng 465 mỗi phía, chuỗi 4800 quyết định kỳ vọng khoảng 10 báo động sai mỗi phía, nên một báo động lẻ ở T2 khi quá trình còn ổn định là bình thường và không có bằng chứng thay đổi.

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: T4 có KTC [0.91, 1.00], nằm trên 0.80. T6 có KTC [0.50, 0.75], nằm dưới 0.80.
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362, tương đương khoảng 4 tháng nếu có khoảng 100 ứng viên nữ mỗi tháng. Đây là cận dưới theo xấp xỉ của bài với H0 DI = 0.91, kiểm định một phía, α = 0.05 và lực 0.80. Phép tính giả định tỷ lệ duyệt nam đã biết.
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Báo hằng tháng DI, KTC 95% và số hồ sơ theo giới. Khi mẫu tháng còn nhỏ, bổ sung kết quả gộp theo cửa sổ trượt cho các tháng cùng cấu hình và cùng điều kiện vận hành. Nếu có tín hiệu giảm mạnh hoặc thay đổi cấu hình, rà soát riêng ngay trong tháng theo ngưỡng vận hành.

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu: [1] Gộp sáu tháng che mất PSI T4 = 1.29 và không chứng minh được từng tháng ổn định. [3] 240 phép kiểm không hiệu chỉnh đa kiểm định nên p < 0.05 không đủ để kết luận trôi hay huấn luyện lại ngay. [5] Nhật ký không ghi bản cập nhật mô hình; DI tăng từ 0.91 lên 0.99 không chứng minh thay đổi đó gây cải thiện công bằng. [6] Chọn ngưỡng sau khi xem sáu tháng để chỉ một tháng vượt là đặt ngưỡng hậu nghiệm, không phải kiểm định đã đăng ký trước. [8] Không thấy trôi đầu vào không chứng minh độ chính xác giữ nguyên; T6 còn có ngưỡng 0.58 chưa được duyệt và thiếu nhãn kết quả thật. [10] p = 0.03 không qua hiệu chỉnh đa kiểm định, PSI Loại xe T5 chỉ 0.02 nên chưa phải bằng chứng trôi nghiêm trọng để dừng mô hình.

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): 843; 6.128; 1.709; 29.775 lượt nhập viện. TP = 2.552 − 1.709; FP = 6.971 − 843; TN = (38.455 − 2.552) − 6.128. [Wong và cộng sự, JAMA Internal Medicine 2021](https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2781307).
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: 843/2.552 = 33,0%; 843/6.971 = 12,1%; 29.775/35.903 = 82,9%; 6.971/843 ≈ 8,27 cảnh báo cho một ca thật (khoảng 8 lượt cần xem nếu làm tròn như bài báo).
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: Nếu thời điểm khởi phát được xác định quanh lúc bác sĩ bắt đầu can thiệp, dữ liệu gần thời điểm ấy có thể phản ánh sự nghi ngờ và hành động của bác sĩ. Mô hình khi đó học dấu hiệu của việc đã nhận ra bệnh, nên AUC lúc phát triển có thể cao mà không chứng minh được khả năng cảnh báo sớm hơn lâm sàng.
- Một lý do AUC theo khung giờ bị lệch: Nhiều dự đoán theo giờ của cùng một lượt nhập viện không độc lập; tính mỗi giờ như một quan sát riêng làm các giờ dễ dự đoán lặp lại nhiều lần và làm nhẹ tác động của vài cảnh báo sai gây mệt mỏi cho bác sĩ. Bài báo ghi AUC theo lượt là 0,63, còn theo khung giờ là 0,72–0,76.
- Giai đoạn COVID hiện ra ở kiểm định nào: CUSUM trên chuỗi tỷ lệ cảnh báo (thay chuỗi tỷ lệ đề xuất duyệt trong bài bằng tỷ lệ cảnh báo theo tuần/tháng) có thể phát hiện thay đổi kéo dài. Cần đối chiếu số bệnh nhân làm mẫu số và nhật ký vận hành; tăng cảnh báo chưa đủ để kết luận hiệu năng mô hình giảm khi chưa có nhãn thật.

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: Tỷ lệ cảnh báo là 1363/6634 = 20.55% ở tuần +21 và 953/10159 = 9.38% ở tuần −21; hiệu +11.16 điểm phần trăm, KTC Wald 95% [10.04, 12.29] điểm phần trăm, không chứa 0 (giả định các bệnh-nhân-ngày độc lập).
- Tuần CUSUM báo động: +14 tuần. Dùng sáu tuần đầu làm nền (trung bình tỷ lệ 8.99%, độ lệch chuẩn mẫu 0.00434), z của tỷ lệ cảnh báo và CUSUM một phía k = 0.5, h = 5; tổng tích lũy vượt h tại tuần +14.
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: Lớn hơn; tương quan giữa nhiều ngày của cùng bệnh nhân làm cỡ mẫu hiệu dụng nhỏ hơn, sai số chuẩn tăng và kiểm định coi các ngày độc lập thường cho p-value quá nhỏ.
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: Biến động cơ cấu bệnh nhân là tín hiệu trôi đầu vào/dân số; tỷ lệ cảnh báo tăng khi số bệnh-nhân-ngày giảm cũng có thể báo hiệu thay đổi quan hệ giữa đầu vào và đầu ra, nhưng không đủ nhãn sepsis để kết luận trôi khái niệm hay mô hình hỏng. Cần điều tra cùng nhật ký vận hành và đánh giá lại khi có kết quả thật.

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: Đây là mốc sàng lọc theo tỷ số tỷ lệ tuyển chọn. Trong bài, KTC của T5 là [0.71, 0.96] và chứa 0.80, còn KTC của T6 là [0.50, 0.75] và nằm dưới mốc. Cỡ mẫu và độ bất định ảnh hưởng đến cách diễn giải tỷ số. [29 CFR § 1607.4(D), văn bản được dùng trong bài](https://www.law.cornell.edu/cfr/text/29/1607.4).
- Rủi ro còn lại nếu bỏ báo cáo DI: Theo giả định của đề bài, chênh lệch tuyển chọn và rủi ro tác động bất lợi vẫn có thể tồn tại. Bỏ báo cáo làm giảm khả năng phát hiện sớm, điều tra nguyên nhân và lưu bằng chứng. Cần xem xét riêng nghĩa vụ áp dụng của từng nơi triển khai, gồm yêu cầu kiểm toán tại NYC và giám sát sau triển khai theo EU AI Act khi thuộc phạm vi áp dụng.
- Câu gửi Ủy ban: Đề nghị đặt và rà soát ngưỡng DI dựa trên mức nền đã kiểm định, hậu quả của chênh lệch đối với ứng viên, khoảng tin cậy, cỡ mẫu và nghĩa vụ tại nơi triển khai.
