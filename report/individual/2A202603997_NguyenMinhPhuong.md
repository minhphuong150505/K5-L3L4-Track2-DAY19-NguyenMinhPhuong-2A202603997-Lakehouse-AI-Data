# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Minh Phương
- MSSV: 2A202603997
- Lớp: H201
- Repo bài nộp: [K5-L3L4-Track2-DAY19-NguyenMinhPhuong-2A202603997-Lakehouse-AI-Data](https://github.com/minhphuong150505/K5-L3L4-Track2-DAY19-NguyenMinhPhuong-2A202603997-Lakehouse-AI-Data)
- Commit được nộp: `e8a32b966e74027bedc3460b4180bb10e96b073c`
- Môi trường chuẩn bị: Python 3.12.3, Ubuntu 24.04.4 LTS, NumPy 2.0.2, pytest 8.4.2. Cập nhật nếu bạn dùng môi trường khác để chạy bài.

## 2. Tóm tắt cách làm

Lab 19 dùng corpus tổng hợp LogiX-VN để thực hành truy vấn dữ liệu theo snapshot, theo dõi vòng đời của bản ghi bị xóa và cập nhật vector theo hash nội dung. Engine mô phỏng lưu dữ liệu bằng JSON/JSONL. Embedder sinh vector xác định từ hash để đo số lần tính lại.

Phần triển khai và các checkpoint đã hoàn thành: [Điền sau khi tự kiểm tra].

## 3. Kết quả và bằng chứng

Mã nguồn nằm trong [template.py](../../lab/src/template.py). Kiểm tra tệp được bảo vệ trả về `FROZEN OK: 17/17 protected files match.` Chương trình mẫu chạy hết mà không phát sinh lỗi. Các bài kiểm thử chức năng và manifest sẽ được bổ sung sau khi hoàn thành các hàm trong mẫu.

### M1 — Time Travel và Run Manifest

Tiêu chí của đề là đọc được chính sách COD 1.5% từ snapshot đã ghim và 2.0% từ snapshot mới nhất. Con trỏ hiện tại sau truy vấn vẫn trỏ đến v2.

Quan sát thực tế, ID các snapshot và đường dẫn manifest: [Điền sau khi chạy M1].

### M2 — Direct Path và Catalog

Tiêu chí của đề là đọc được 8 dòng qua direct path, xác nhận thao tác ghi trực tiếp bị từ chối và ghi được dòng thứ 9 qua catalog với snapshot mới.

Số dòng thực tế, lỗi khi thử ghi và ID snapshot mới: [Điền sau khi chạy M2].

### M3 — Delete-But-Still-There

Tiêu chí của đề là sau xóa logic, chunk biến mất khỏi snapshot mới nhất nhưng vẫn còn trong snapshot cũ và trên đĩa. Sau khi expire, catalog không truy vấn được snapshot cũ. Sau bước dọn file mồ côi, file của chunk bị thu hồi được xóa khỏi đĩa.

Kết quả truy vấn và trạng thái file ở từng bước: [Điền sau khi chạy M3].

### M4 — Hash-Keyed Incremental Re-Embed

Tiêu chí của đề là 8 lượt gọi embedder cho corpus v1 ở 64 chiều, 2 lượt cho cập nhật v2 ở 64 chiều và 8 lượt khi chuyển sang 128 chiều. Bảng cuối có 18 hàng vector với cả hai kích thước.

Số lượt gọi và số hàng vector đo được: [Điền sau khi chạy M4].

### M5 — Partition Pruning

Tiêu chí của đề là kế hoạch gồm 4 file, bỏ qua ít nhất 2 file và trả về đúng `CHUNK-COD-01A` và `CHUNK-COD-01B`.

Số file bị bỏ qua và ID các chunk trả về: [Điền sau khi chạy M5].

### Stretch S1 — v2→v3 (tùy chọn, +5)

Nếu làm S1, dẫn log hai test stretch, snapshot 8/7 dòng, row ID và sidecar JSON mô phỏng deletion vector. Điểm +5 ghi riêng ngoài 100 điểm core; nếu bỏ qua, ghi rõ.

## 4. Quyết định kỹ thuật

Chọn một quyết định ảnh hưởng kết quả, giải thích đầu vào/đầu ra và đánh đổi. Phân biệt khái niệm production với phần engine mô phỏng.

## 5. Khó khăn và cách xử lý

Ghi lỗi thực tế, cách tái hiện, sửa đổi và kiểm tra lại.

## 6. Tự đánh giá và sử dụng AI

Đối chiếu từng CP với docs/RUBRIC.md, nêu phần chưa đạt. Ghi công cụ AI, mục đích sử dụng và việc bạn đã tự kiểm chứng.

## 7. Tài liệu tham khảo

- [Hướng dẫn thực hành Lab 19](../../docs/student_guide.md) quy định trình tự thao tác và cách lưu bằng chứng.
- [Rubric Lab 19](../../docs/RUBRIC.md) quy định tiêu chí kiểm tra theo milestone.
