# Ghi chép Lab 11

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Tháng 3 và tháng 4 đều có PSI cao. Vì sao nhóm xử lý hai tháng khác nhau: Tháng 3 có PSI lớn nhất là `0.17` ở đặc trưng số năm kinh nghiệm do chiến dịch `TD-02`, nhưng tỷ lệ khớp với nhân viên vẫn giữ ở `0.69` và lệch tỷ lệ duyệt chỉ `0.07` nên nhóm xếp mức `CANH_BAO` và điều tra tiếp. Ngược lại, tháng 4 có PSI điểm bài kiểm tra vọt lên `1.29` kèm tỷ lệ khớp rơi xuống `0.57` (tỷ lệ đảo tăng lên `0.43`) và lệch tỷ lệ duyệt `0.32` do đổi bộ đề `TD-03`, cho thấy trôi khái niệm nghiêm trọng nên phải `TAM_DUNG` ngay.
- Tháng 6 không có biểu đồ trôi nào giải thích được tỷ lệ duyệt giảm. Điều gì trong vết kiểm toán đã giải thích, và nếu không có sổ đăng ký thì sao: Biểu đồ PSI đầu vào tháng 6 chỉ ở mức `0.17` (tương đương `0.18` của tháng 5), nhưng nhật ký quyết định và `tai_hien.py` cho thấy cả `800` hồ sơ đều bị chấm ở ngưỡng `0.58` thay vì `0.50` đã duyệt mà không có dòng nào trong `nhat-ky-thay-doi.csv`, làm `84` hồ sơ đổi đề xuất và `DI_GIOI_TINH` rơi xuống `0.62`. Nếu không có sổ đăng ký lưu ngưỡng chuẩn `0.50` và mã băm mô hình `2d8267ed`, nhóm sẽ nhầm đây là trôi dữ liệu hoặc trôi công bằng và huấn luyện lại mô hình một cách sai lầm.
- Một ngưỡng nhóm đặt ở chu trình 3 mà sau Lab nhóm muốn sửa, và vì sao: Sau Lab, nhóm muốn giữ ngưỡng dừng `LECH_TY_LE_DUYET` ở mức chặt (`0.12`, cảnh báo `0.08`) và bổ sung cơ chế giám sát gộp nhiều tháng cho `DI_GIOI_TINH` thay vì chỉ nhìn từng tháng đơn lẻ `100` hồ sơ nữ. Lý do là ở tháng 6, `LECH_TY_LE_DUYET` (`0.14`) bắt được ngay thay đổi ngưỡng bất thường từ `0.50` lên `0.58`, trong khi với cỡ mẫu nữ nhỏ ở T1–T4 (`95`–`112` hồ sơ), chỉ số `DI_GIOI_TINH` đơn lẻ dễ dao động ngẫu nhiên và thiếu lực kiểm định.

## Nguồn đã kiểm lại

- `ket-qua/theo-doi.md`, `ket-qua/canh-bao.md`, `ket-qua/so-mo-hinh.json`, `du-lieu/nhat-ky-thay-doi.csv` và `ngay-11/ca-that.md` (lệnh SEC 3-15570, báo cáo NYDFS 3/2021, hướng dẫn Fed SR 11-7).
