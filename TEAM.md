# TEAM · Track 5 · Day 11

- **Tên nhóm**: TreDL
- **Lớp**:
- **Nhóm đọc chéo ma trận kiểm soát của chúng tôi**: tieuvuongquoc

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 11 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | mynameduyjob | | | Setup repo & Charter; Lab 11 (Mục 1–2 báo cáo); Phần B (Mục 0–1); Capstone (`ma-tran-kiem-soat.csv` G1–G4); Phần C (CBPE) |
| 2 | ZuyNoNguyen | | | Lab 11 (Mục 3–5 báo cáo); Phần B (Mục 2–3: đa kiểm định, CUSUM); Capstone (`ma-tran-kiem-soat.csv` GS, G5, TD, NG); Phần C (Split conformal) |
| 3 | danh1126 | | | Lab 11 (Mục 6 đối chiếu ca thật, ghi `lab-11.md`); Phần B (Mục 4–5, chạy `labkit --phan-b`); Capstone (mục Vòng đời mô hình trong `charter-v0.md`, chạy `labkit --capstone`); Phần C (Ký số & đề xuất) |

## Vai trong ba chu trình và Lab 11

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-11/lab-11.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Cổng và bằng chứng | mynameduyjob | ZuyNoNguyen | danh1126 |
| Chu trình 2 · Tái hiện quyết định | danh1126 | mynameduyjob | ZuyNoNguyen |
| Chu trình 3 · Ngưỡng | ZuyNoNguyen | danh1126 | mynameduyjob |
| Lab 11 | mynameduyjob | ZuyNoNguyen | danh1126 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @mynameduyjob

- Việc đã làm: Fork và thiết lập repo nhóm, thực hiện đăng ký mô hình `DriverFast 2.0` qua cổng trong `so-mo-hinh.json`, viết Mục 1–2 báo cáo vòng đời, dự thảo đăng ký trước giả thuyết Phần B (Mục 0–1), điền 4 kiểm soát đầu (`G1`–`G4`) trong `ma-tran-kiem-soat.csv` và phân tích CBPE (Phần C).
- Điều học được: Phân tách nhiệm vụ tại từng cổng phê duyệt giúp ngăn nhóm phát triển tự duyệt mô hình, và việc đăng ký trước giả thuyết (H0, H1, α) trước khi xem dữ liệu giúp tránh HARKing khi đặt ngưỡng PSI.

### @ZuyNoNguyen

- Việc đã làm: Điều tra sự cố tháng 6 (`tai_hien.py`), viết Mục 3–5 báo cáo vòng đời (giám sát con người & đề xuất), phân tích đa kiểm định (Bonferroni/BH) và CUSUM ở Phần B, điền 4 kiểm soát vận hành (`GS`, `G5`, `TD`, `NG`) trong `ma-tran-kiem-soat.csv` và phân tích Split conformal (Phần C).
- Điều học được: Biểu đồ trôi đầu vào (PSI) không phát hiện được thay đổi cấu hình trái phép (ngưỡng `0.58` ở T6), và trên chuỗi dài cần hiệu chỉnh đa kiểm định kết hợp ARL0 của CUSUM để phân biệt tín hiệu thật với báo động sai.

### @danh1126

- Việc đã làm: Đối chiếu ba ca thật (Knight Capital, Apple Card/NYDFS, SR 11-7) ở Mục 6, ghi chép tổng kết `ngay-11/lab-11.md`, phân tích lực kiểm định DI và bắt lỗi monitoring theatre (Phần B Mục 4–5), viết mục Vòng đời mô hình trong `charter-v0.md`, phân tích ký số OMS/HMAC (Phần C) và chạy kiểm tra `labkit`.
- Điều học được: Với cỡ mẫu nữ nhỏ (~100/tháng), chỉ số DI đơn lẻ thiếu lực kiểm định nên cần gộp nhiều tháng kèm KTC 95%, đồng thời cần ký số cấu hình vận hành để chặn thay đổi ngoài cổng ngay trước khi chạy.
