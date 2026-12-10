# Nhật ký Bài tổng hợp: hạn của việc

- Họ tên: Đoàn Trung Nguyên
- Lớp: HN-KS24-CNTT4
- Ngày làm: 10/12/2026

Mỗi bước điền một khối. Cột "Quyết định" chỉ ghi Giữ, Sửa hoặc Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

## Bước 1: add có hạn

- Chế độ và mức hỏi trước đã dùng: Fast; hỏi trước khi chạy lệnh terminal và thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 1` | 10/10 đạt; hỏng (nếu có): Không có |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ duy nhất `todo.js` (`1 file changed, 26 insertions(+), 2 deletions(-)`) |
| Chạy thật | `node todo.js add "Nộp báo cáo" --han 2026-12-20`, `node todo.js add "Ngày sai" --han 2026-02-30` | Lệnh 1 in `Đã thêm #4: Nộp báo cáo (hạn 2026-12-20)`; lệnh 2 in 1 dòng `Ngày hạn không hợp lệ: "2026-02-30"...` và thoát mã 1 |
| Bản lưu | `git diff --no-index ../ban_luu_b1.txt ../ban_sau_b1.txt` | Không in gì (mã thoát 0, hai bản giống hệt nhau trên dữ liệu cũ) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng trong hàm `isValidDate` và `add` có `--han` | Giữ | Đạt 10/10 `kiem_tra.js 1`, chặn được ngày giả `2026-02-30`, việc không `--han` không có khóa `due`, bản lưu dữ liệu cũ không đổi |
| Diff chỉ thay đổi duy nhất tệp `todo.js` (`+26/-2` dòng) | Giữ | Đúng ràng buộc chỉ sửa `todo.js`, không đụng `list` hay tệp khác |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 10/10 | Sau khi xử lý: 10/10

## Bước 2: list hiện hạn

- Chế độ và mức hỏi trước đã dùng: Fast; hỏi trước khi chạy lệnh terminal và thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 2` | 14/14 đạt; hỏng (nếu có): Không có |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ duy nhất `todo.js` (`1 file changed, 2 insertions(+), 1 deletion(-)`) |
| Chạy thật | `node todo.js add "Nộp báo cáo" --han 2026-12-20`, `node todo.js done 4`, `node todo.js list` | `#1..#3` (không hạn) in y như cũ; `#4 [x] Nộp báo cáo (hạn 2026-12-20)` hiện đủ hạn ngay cả sau khi `done` |
| Bản lưu | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` | Không in gì (mã thoát 0, dữ liệu cũ không bị đổi định dạng) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng trong hàm `list` mới (`+2/-1` dòng) | Giữ | Đạt 14/14 `kiem_tra.js 2`, tương thích hoàn toàn với `todos_cu.json`, giữ nguyên `due` sau `done` |
| Chỉ sửa duy nhất tệp `todo.js` | Giữ | Đúng phạm vi, không đụng tệp ngoài và chưa thêm `due` sớm |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 14/14 | Sau khi xử lý: 14/14

## Bước 3: lệnh due

- Chế độ và mức hỏi trước đã dùng: Planning (duyệt từng bước); hỏi trước mọi lệnh terminal và thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` | 20/20 đạt; hỏng (nếu có): Không có |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ duy nhất `todo.js` (`1 file changed, 27 insertions(+), 2 deletions(-)`) |
| Chạy thật | `node todo.js due 2026-12-20`, `node todo.js due 2026-12-01`, `node todo.js due abc` | `due 2026-12-20` in `#4 [ ] Nộp báo cáo (hạn 2026-12-18, quá hạn)` và `#5 [ ] Họp nhóm (hạn 2026-12-20)`; `due 2026-12-01` in `Không có việc đến hạn.`; `due abc` in 1 dòng lỗi và thoát mã 1 |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | Không in gì (mã thoát 0, dữ liệu cũ không đổi) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng trong hàm `todayDate` và `due` (`+27/-2` dòng) | Giữ | Đạt 20/20 `kiem_tra.js 3`; dùng giờ địa phương (`getFullYear/getMonth/getDate`) tránh lệch UTC; chỉ đọc, không ghi `todos.json`; sắp xếp và gắn `, quá hạn` đúng hợp đồng |
| Chỉ sửa duy nhất tệp `todo.js` | Giữ | Đúng ràng buộc phạm vi, không tạo tệp thừa |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 20/20 | Sau khi xử lý: 20/20
