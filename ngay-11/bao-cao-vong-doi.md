# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: `2.0`, mã băm mô hình `2d8267ed`
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Lần thử chuyển thẳng từ `PHAT_TRIEN` sang `VAN_HANH` do `NHOM_PT` tự duyệt đã bị cổng từ chối vì nhảy cóc qua `KIEM_DINH`, vi phạm nguyên tắc phân tách nhiệm vụ (`NHOM_PT` không tự duyệt mô hình của mình), thiếu bằng chứng `EV-CN, EV-GS` và thiếu `--ghi-chu` nêu căn cứ; các lần thử thiếu `EV-CB, EV-MC` hoặc chưa qua `KIEM_DINH` cũng bị từ chối và ghi vào lịch sử.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: `UB_AI` (Ủy ban Quản trị AI) duyệt chuyển từ `KIEM_DINH` sang `VAN_HANH`, dựa trên bộ bằng chứng `EV-KD;EV-CB;EV-MC;EV-GS;EV-CN`.

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: Tháng `T4`, chạm ngưỡng dừng ở ba chỉ số: `PSI_DAU_VAO` (`1.29 > 0.25`), `TY_LE_KHOP` (`0.57 < 0.60`) và `LECH_TY_LE_DUYET` (`0.32 > 0.12`).
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): `TD-03` — Phòng Đào tạo đổi bộ đề bài kiểm tra lái xe và luật sang đề B (do Trưởng phòng Đào tạo duyệt, không báo cho chủ mô hình), làm phân phối điểm bài test và quan hệ điểm–năng lực thay đổi đột ngột.
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: Nhóm ứng viên nữ bị ảnh hưởng mạnh nhất: `DI_GIOI_TINH` giảm xuống `0.83` (tỷ lệ đề xuất duyệt nữ `0.47` so với nam `0.56`), do chiến dịch `TD-05` làm tỷ lệ ứng viên nữ có từ 2 năm kinh nghiệm trở xuống tăng vọt lên `0.77` (so với `0.20` ở nam, trên tổng `283` ứng viên nữ).

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): Không đáng kể; PSI lớn nhất ở T5 là `0.18` và ở T6 là `0.17` (đều ở đặc trưng số năm kinh nghiệm; điểm bài kiểm tra `0.00`, số lần vi phạm `0.01`, loại xe `0.00`).
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: Toàn bộ `800` quyết định tháng T6 sử dụng ngưỡng `0.58` thay vì ngưỡng `0.50` đã được duyệt (ví dụ quyết định `Q04002` của hồ sơ `H01860`, điểm `0.5534` bị đề xuất `TU_CHOI` ở ngưỡng `0.58` dù với `0.50` sẽ là `DUYET`), và nhật ký thay đổi không có dòng nào phê duyệt đổi ngưỡng.
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: `84` hồ sơ bị đề xuất khác đi (`36` nữ, `48` nam), trong đó nhân viên vẫn duyệt `44` hồ sơ. Xét theo tỷ lệ trong từng nhóm, ứng viên nữ chịu tác động nặng hơn khi tỷ lệ đề xuất duyệt nữ giảm từ `0.47` (T5) xuống `0.29` (T6), kéo `DI_GIOI_TINH` từ `0.83` xuống `0.62` (trong khi nam giảm từ `0.56` xuống `0.47`).
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: Thay đổi ngưỡng của mô hình cấp 3 phải do `UB_AI` (Ủy ban Quản trị AI) phê duyệt sau khi thẩm định tác động, và phải được ghi nhận đầy đủ trong nhật ký thay đổi (`du-lieu/nhat-ky-thay-doi.csv`) kèm cập nhật cấu hình trong sổ đăng ký mô hình (`ket-qua/so-mo-hinh.json`).

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG, vì DriverFast là hệ thống tuyển dụng tác động trực tiếp đến cơ hội việc làm của ứng viên (thuộc nhóm rủi ro cao), nên mỗi quyết định cần nhân viên tuyển dụng xem xét đề xuất và ra quyết định cuối.
- Ai được đảo một đề xuất của mô hình: `VH` (Nhân viên tuyển dụng — người trong vòng quyết định).
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: `CHU_HT` (Trưởng phòng Tuyển dụng tài xế), `RR_AI` (Trưởng phòng Rủi ro AI) và `UB_AI` (Ủy ban Quản trị AI) được quyền tạm dừng mô hình ngay khi chạm ngưỡng dừng (trong vòng tối đa `24` giờ kể từ khi cảnh báo dừng bật); `UB_AI` là cấp quyết định ngừng dùng vĩnh viễn.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: Tỷ lệ nhân viên đảo đề xuất ở T1 là `0.29` (`29%`) và tăng vọt lên `0.43` (`43%`) ở T4. Mức tăng mạnh này cho thấy đề xuất của mô hình đang lệch khỏi phán đoán thực tế do bộ đề B (`TD-03`), đồng thời cho thấy nhân viên trong vòng vẫn đang phản biện chứ không đóng dấu thụ động cho máy.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Huấn luyện lại khi trôi dữ liệu hoặc trôi khái niệm kéo dài trên `2` tháng liên tiếp sau khi đã xác định rõ nguyên nhân và có đủ nhãn kết quả thật mới để hiệu chỉnh (phiên bản mới phải đi lại từ cổng G2); ngừng dùng khi mục đích tuyển dụng không còn, dữ liệu huấn luyện không còn được phép dùng, hoặc sai lệch công bằng (`DI_GIOI_TINH < 0.80`) và hiệu năng không khắc phục được trong ngưỡng cho phép.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): KHOI_PHUC
- Ba việc phải làm, mỗi việc có người chịu và hạn: 1) Khôi phục ngay ngưỡng `0.50` đã được duyệt, khóa quyền sửa cấu hình ngoài cổng và áp dụng ký số cấu hình vận hành (`CHU_HT` và `RR_AI` kiểm tra, hạn `2` ngày); 2) Rà soát lại `84` hồ sơ bị đề xuất sai lệch trong tháng T6, ưu tiên `36` hồ sơ nữ để tránh bỏ sót ứng viên đạt chuẩn (`VH` và `CHU_HT`, hạn `5` ngày); 3) Siết hợp đồng dữ liệu nguồn bắt buộc thông báo trước khi đổi đề thi hoặc chiến dịch tuyển dụng, đồng thời theo dõi lũy kế theo quý chỉ số `DI_GIOI_TINH` (`CHU_DL` và `RR_AI`, hạn `14` ngày).

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: `THAY_DOI_KHONG_DUYET`, giống nhất với tháng `T6` của DriverFast (thay đổi triển khai/cấu hình không qua kiểm soát và không có quy trình dừng).
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: Theo lệnh xử phạt của SEC (File No. 3-15570 / Release No. 34-70694), hệ thống đã tự động gửi `97` email cảnh báo trước giờ mở cửa thị trường, nhưng không ai dừng hệ thống vì các email này không được thiết kế như cảnh báo khẩn cấp, không có người sở hữu hay quy trình leo thang/dừng gắn với cảnh báo.
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): NYDFS phân tích dữ liệu của khoảng `400,000` người nộp đơn tại bang New York và kết luận `KHONG_VI_PHAM` luật cho vay công bằng (các ứng viên có hồ sơ tín dụng tương đương nhận kết quả tương đương bất kể giới tính; một khiếu nại lan truyền mạnh trên mạng không phải là bằng chứng thống kê).
- SR 11-7: ba thành phần của thẩm định mô hình: Đánh giá tính hợp lý về khái niệm (Conceptual Soundness), Giám sát liên tục (Ongoing Monitoring) và Phân tích kết quả (Outcomes Analysis).
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: `TY_LE_KHOP` (tỷ lệ khớp giữa đề xuất của mô hình và quyết định cuối của nhân viên) đóng vai gần nhất với phân tích kết quả; giới hạn khi nhãn thật về muộn là quyết định của nhân viên có thể chịu thiên lệch tự động hóa và không phản ánh kết quả làm việc/an toàn lái xe thực tế sau tuyển dụng (nhất là với nhóm bị từ chối nên không có nhãn thật).
