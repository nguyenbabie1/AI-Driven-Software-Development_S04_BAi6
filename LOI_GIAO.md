# Lời giao cho từng bước

Họ tên: Đoàn Trung Nguyên
Lớp: HN-KS24-CNTT4

Mỗi bước một khung bốn phần, nhỏ hơn khung tổng ở `THIET_KE.md`. Khung bước sau phải nói rõ bước trước đã xong những gì (đó là phần Bối cảnh của nó). Tiêu chí mỗi bước 3 đến 6 gạch. Commit khung của bước **trước khi giao** (`Yêu cầu bước K`); đã commit thì không sửa khối `text` đó nữa, câu sửa gửi thêm cho agent thì ghi vào nhật ký.

## Bước 1

```text
Mục tiêu: Mở rộng lệnh `add` trong `todo.js` để hỗ trợ tùy chọn `--han <YYYY-MM-DD>` ở cuối lệnh, kiểm tra ngày có thật trên lịch và lưu trường `due` vào `todos.json`.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, hiện có ba lệnh `add`, `list`, `done` hoạt động theo `HOP_DONG.md`. Dữ liệu lưu trong `todos.json` cùng thư mục. Chưa có tính năng hạn nào được cài đặt.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Chưa sửa `list`, chưa thêm `due`. Việc không có `--han` phải chạy y như cũ và KHÔNG có trường `due` trong `todos.json`. Ngày phải đúng định dạng `YYYY-MM-DD` và có thật trên lịch (chặn `2026-02-30`). Khi lỗi phải in đúng một dòng lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.

Tiêu chí hoàn thành:
- Thêm việc có hạn: `node todo.js add "Đặt phòng họp" --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` và lưu `due: "2026-12-20"` trong `todos.json`.
- Tên nhiều từ không cần dấu nháy: `node todo.js add Gửi lịch demo --han 2026-12-21` in `Đã thêm #1: Gửi lịch demo (hạn 2026-12-21)`.
- Thêm việc không có `--han`: `node todo.js add "A"` in `Đã thêm #1: A` và đối tượng việc trong `todos.json` không chứa khóa `due`.
- Ngày sai định dạng, ngày không có thật hoặc thiếu giá trị sau `--han`: `node todo.js add "A" --han 20-12-2026`, `node todo.js add "A" --han 2026-02-30`, và `node todo.js add "A" --han` đều in đúng 1 dòng lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Lệnh cũ không bị ảnh hưởng: `node todo.js list` và `node todo.js done 1` chạy y như trước.
```

## Bước 2

```text
Mục tiêu: ...
Bối cảnh: ...
Ràng buộc: ...
Tiêu chí hoàn thành:
- ...
```

## Bước 3

```text
Mục tiêu: ...
Bối cảnh: ...
Ràng buộc: ...
Tiêu chí hoàn thành:
- ...
```
