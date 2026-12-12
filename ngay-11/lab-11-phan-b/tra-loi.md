# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Phân phối đặc trưng đầu vào tháng t giống tập gốc | Phân phối đặc trưng đầu vào tháng t lệch khỏi tập gốc | 0.05 | Một phía |
| Đặc trưng × tháng | Phân phối từng đặc trưng độc lập với tháng (không trôi) | Có ít nhất một đặc trưng ở một tháng lệch khỏi phân phối gốc | 0.05 | Một phía |
| Tỷ lệ duyệt theo thời gian | Tỷ lệ đề xuất duyệt ổn định ở mức nền theo thời gian | Tỷ lệ đề xuất duyệt dịch chuyển lên hoặc xuống theo thời gian | 0.05 | Hai phía |
| DI giới tính tháng t | Tỷ lệ duyệt nữ / nam không thấp hơn 0.80 | Tỷ lệ duyệt nữ / nam thấp hơn 0.80 | 0.05 | Hai phía (KTC 95%) |

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: 0.019
- Các tháng bác bỏ H0 ở α đã đăng ký: T3, T4, T5, T6 (cả bốn tháng đều có p bootstrap = 0.0005 < 0.05; T1 có p = 0.1059 và T2 có p = 0.3018 không bác bỏ H0).
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: Ngưỡng 0.10 rất lỏng so với phân phối không (gấp hơn 5 lần phân vị 99 là 0.019 và cao hơn cả giá trị lớn nhất trong 2000 mẫu bootstrap là 0.029). Tuy nhiên, 0.019 chỉ đo ý nghĩa thống kê (nhiễu lấy mẫu ở n = 800), còn 0.10 là ngưỡng kinh nghiệm để sàng lọc độ lớn thực tế của trôi dữ liệu.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Khớp hoàn toàn ở cả bốn đặc trưng (0.017, 0.014, 0.017, 0.012). Hệ số là 1/N vì bootstrap giữ cố định tập gốc M = 977 và chỉ rút lại mẫu tháng N = 800; hệ số 1/M + 1/N chỉ dùng khi cả hai tập đều là mẫu ngẫu nhiên.
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: Không. p-value (0.0005, bị chặn dưới bởi 2000 lần lặp) chỉ phản ánh khả năng xảy ra dưới H0 rất thấp chứ không đo độ lớn hiệu ứng. Về độ lớn, PSI lớn nhất ở T4 lên tới 1.286 (trôi cực lớn ở điểm bài kiểm tra), trong khi ở T6 chỉ là 0.173 (trôi vừa ở số năm kinh nghiệm).

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: 6 / 5 / 5
- Ô bị loại sau hiệu chỉnh: (T5, Loại xe) với χ² = 7.0, p = 3.06e-02 (0.0306).
- Vì sao ô đó nhiều khả năng là báo động sai: Khi thực hiện đồng thời 24 phép kiểm ở α = 0.05, kỳ vọng có 1.2 báo động sai ngay cả khi mọi H0 đều đúng (xác suất có ít nhất một báo sai ≈ 0.71). Giá trị p = 0.0306 không vượt qua ngưỡng Bonferroni (0.00208) lẫn BH (FDR = 0.05), đồng thời PSI của Loại xe ở T5 chỉ là 0.02 (rất nhỏ).

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406 (báo động tăng đầu tiên ở Q02421).
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107 (báo động giảm đầu tiên ở Q04116).
- Báo động không nối được với thay đổi nào trong nhật ký: Báo động giảm ở T2 tại Q01503 (ước lượng bắt đầu Q01494).
- Giải thích bằng ARL0: Với k = 0.5 và h = 5.0, khi quá trình ổn định thì độ dài chạy trung bình đến một báo động sai là ARL0 ≈ 465 quan sát mỗi phía. Trên chuỗi dài 4800 quyết định, việc xuất hiện báo động sai ngẫu nhiên như ở T2 là hoàn toàn bình thường, nên chỉ các báo động nối được với thay đổi trong nhật ký hoặc cột ngưỡng mới là bằng chứng.

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: T4 ([0.91, 1.00]) và T6 ([0.50, 0.75]).
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362 (tương đương khoảng 4 tháng gộp với mức ≈100 ứng viên nữ mỗi tháng).
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Gộp dữ liệu theo cửa sổ trượt nhiều tháng (tối thiểu 4 tháng để đạt ~362 ứng viên nữ) hoặc theo dõi lũy kế khi cỡ mẫu từng tháng nhỏ, đồng thời luôn báo cáo DI kèm KTC 95% thay vì chỉ dùng một điểm ước lượng hàng tháng; giữ mức 0.80 làm ngưỡng sàng lọc để điều tra.

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu: Đoạn 1 gộp cả 4.800 quyết định của 6 tháng làm che lấp cú nhảy PSI theo từng tháng (như 1.29 ở T4). Đoạn 3 chạy 240 phép kiểm mà không hiệu chỉnh đa kiểm định (kỳ vọng 12 báo động sai ở α = 0.05) lại đòi huấn luyện lại ngay khi chưa tìm nguyên nhân. Đoạn 5 kết luận cải thiện công bằng dựa trên mức tăng 0.91 lên 0.99 khi KTC 95% ở T1 ([0.75, 0.99]) và T3 ([0.79, 1.00]) chồng lấn hoàn toàn do n nhỏ. Đoạn 6 tự ý đặt ngưỡng 0.25 sau khi đã xem dữ liệu 6 tháng (HARKing) thay vì đăng ký trước. Đoạn 8 kết luận sai rằng đầu vào ổn định ở T6 đồng nghĩa độ chính xác giữ nguyên, bỏ qua trôi khái niệm và thay đổi ngưỡng trái phép. Đoạn 10 nhầm lẫn ý nghĩa thống kê (p = 0.03, thậm chí bị loại sau hiệu chỉnh đa kiểm định) với độ lớn thực tế (PSI Loại xe T5 chỉ 0.02) để đòi dừng mô hình.

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): TP = 843, FP = 6.128, FN = 1.709, TN = 29.775 (tổng 38.455 lượt nhập viện, 2.552 ca dương tính, 6.971 ca được cảnh báo).
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: Độ nhạy = 33.0% (843/2552) / PPV = 12.1% (843/6971) / Độ đặc hiệu = 82.9% (29775/35903) / Số cảnh báo cho một ca thật ≈ 8.27 (6971/843).
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: Định nghĩa thời điểm khởi phát dựa trên hành động của bác sĩ (như y lệnh cấy máu hoặc kháng sinh) dễ gây rò rỉ thông tin vì mô hình học được dấu hiệu bác sĩ sắp can thiệp thay vì phát hiện nhiễm khuẩn huyết sớm trước khi bác sĩ nhận ra.
- Một lý do AUC theo khung giờ bị lệch: Bệnh nhân nằm viện càng lâu thì đóng góp càng nhiều khung giờ dự báo (đặc biệt các khung giờ âm tính hoặc sau khi đã phát bệnh), làm mẫu không còn độc lập và thổi phồng độ đặc hiệu/AUC giả tạo.
- Giai đoạn COVID hiện ra ở kiểm định nào: Hiện ra ở kiểm định tỷ lệ cảnh báo theo thời gian (CUSUM) và phân phối đầu vào/dân số bệnh nhân (nhóm đặc trưng lâm sàng đầu vào thay đổi khi số bệnh nhân giảm 35% nhưng cảnh báo tăng 43%).

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: Tỷ lệ tuần −21 là 0.0938 (953/10159), tuần +21 là 0.2055 (1363/6634), hiệu = +0.1116, KTC 95% = [0.1004, 0.1229] (không chứa 0).
- Tuần CUSUM báo động: Báo động ngay từ tuần +7 (S+ = 8.32 > 5) và tiếp tục tăng mạnh qua các tuần +14, +21, +28, +35, khớp với thời điểm dịch bùng phát trước khi Michigan Medicine tạm dừng cảnh báo vào tháng 4/2020.
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: p-value thật sẽ lớn hơn con số tính theo giả định độc lập, vì cùng một bệnh nhân nằm nhiều ngày tạo tương quan dương nội tại (cỡ mẫu hiệu dụng nhỏ hơn tổng số bệnh-nhân-ngày, phương sai thật lớn hơn).
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: Có cả trôi đầu vào (cơ cấu bệnh nhân nhập viện thay đổi mạnh khi giảm 35% lượt bệnh nhân thường quy) và khả năng trôi khái niệm (bệnh nhân COVID có các chỉ số sinh tồn giống sepsis nhưng không phải sepsis do vi khuẩn). Khi chưa có nhãn sepsis, ta kết luận được hệ thống đang có dịch chuyển tỷ lệ cảnh báo bất thường so với nền và gây quá tải cảnh báo, đủ căn cứ để tạm dừng và điều tra mà không cần chờ nhãn.

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: Quy tắc 4/5 vốn là phép sàng lọc (rule of thumb) chứ không phải kiểm định giả thuyết, vì ngay §1607.4(D) đã lưu ý chênh lệch trên cỡ mẫu nhỏ không có ý nghĩa thống kê có thể không coi là tác động bất lợi (như ở T1–T3, n ≈ 100 thì KTC 95% đều chứa 0.80).
- Rủi ro còn lại nếu bỏ báo cáo DI: Rủi ro pháp lý theo Title VII và án lệ disparate impact vẫn còn nguyên, bên cạnh nghĩa vụ bắt buộc theo NYC Local Law 144 (công bố impact ratio) và EU AI Act (giám sát sau triển khai và quản trị rủi ro công bằng cho hệ thống tuyển dụng Phụ lục III).
- Câu gửi Ủy ban: Dù EEOC hủy bỏ phần diễn giải quy tắc 4/5 trong 29 CFR 1607, nhóm vẫn giữ ngưỡng sàng lọc DI = 0.80 kết hợp khoảng tin cậy 95% gộp nhiều tháng làm bằng chứng nội bộ để phòng ngừa rủi ro Title VII, EU AI Act và NYC Local Law 144.
