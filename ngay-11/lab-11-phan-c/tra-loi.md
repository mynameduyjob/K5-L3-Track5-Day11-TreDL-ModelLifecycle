# Tờ trả lời Lab 11 · Phần C (thưởng, tối đa +10)

> Thay mỗi `…`. Giữ nguyên chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, giữ đúng 3 chữ số thập phân.

## 1 · CBPE

- Tháng CBPE ước lượng lệch nhất: T4 (chênh +0.214).
- Độ chính xác ước lượng và thật của tháng đó: ước lượng 0.780, thật 0.566.
- Giả định CBPE bị vi phạm và thay đổi nào trong nhật ký gây ra: Giả định không có trôi khái niệm (quan hệ giữa điểm dự báo và nhãn thật giữ nguyên) và dữ liệu không rơi vào vùng chưa thấy bị vi phạm, do thay đổi TD-03 (đổi sang đề bài kiểm tra B dễ hơn mà không báo cho chủ mô hình).
- CBPE có bắt được thay đổi ngưỡng T6 không, vì sao: Không (CBPE ước lượng 0.698 so với thật 0.664, chênh 0.034), vì CBPE chỉ cộng xác suất hiệu chỉnh theo đề xuất ở ngưỡng đang chạy mà không biết ngưỡng 0.58 là trái phép so với 0.50.

## 2 · Conformal

- q̂: 0.6767 (0.677)
- Tháng độ phủ thấp nhất và độ phủ: T4, độ phủ 0.741.
- Nhóm giới có độ phủ thấp hơn ngay cả ở T1: Nữ (độ phủ T1 của Nữ là 0.848 so với Nam 0.911).
- Vì sao bảo đảm 90% không còn đúng ở tháng đó: Ở T4 dữ liệu không còn hoán đổi được (exchangeable) với tập hiệu chuẩn T1 do trôi khái niệm từ TD-03; ngoài ra bảo đảm 90% là trung bình chung chứ không bảo đảm cho từng nhóm giới riêng lẻ.
- Tín hiệu nào của conformal có ngay khi chưa có nhãn: Số ca có tập dự đoán hai nhãn {DUYET, TU_CHOI} (tức mô hình không đủ chắc và cần chuyển người xét; ví dụ T4 giảm còn 257 ca so với 379 ở T1 do điểm đề B cao khiến mô hình tự tin giả tạo).

## 3 · Ký số

- Tháng bị từ chối chạy: T6
- Số quyết định bị lật: 84
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: Chữ ký trên tuyên bố sẽ báo không hợp lệ và hệ thống từ chối nạp cấu hình để chạy.
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: Sigstore dùng chứng thư ngắn hạn (Fulcio) gắn với danh tính OIDC và ghi vào nhật ký minh bạch công khai bất biến (Rekor) thay vì dùng khóa bí mật đối xứng chia sẻ chung, nên không lo lộ khóa và có vết kiểm toán công khai không thể chối bỏ.

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn: Dùng ký số (OMS/Sigstore) tại cổng G4 để chặn cấu hình hoặc mô hình bị sửa trái phép trước khi chạy (giới hạn: không phát hiện trôi dữ liệu/trôi khái niệm); dùng Split Conformal biến thể Mondrian để chuyển các ca không chắc chắn cho người xét và đảm bảo độ phủ đồng đều giữa Nam/Nữ (giới hạn: mất bảo đảm độ phủ 90% khi dữ liệu không còn hoán đổi được như T4 và phải chờ nhãn mới đo được độ phủ); dùng CBPE ước lượng sớm hiệu năng trong lúc nhãn về muộn (giới hạn: ước lượng sai lệch khi xảy ra trôi khái niệm hoặc dữ liệu rơi vào vùng mô hình chưa thấy).
