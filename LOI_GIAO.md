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
Mục tiêu: Cập nhật lệnh `list` trong `todo.js` để hiển thị `(hạn <ngày>)` cho các việc có trường `due`, đồng thời giữ nguyên định dạng cho việc không có hạn và dữ liệu cũ.

Bối cảnh: Bước 1 đã hoàn thành và đạt 10/10 test (`kiem_tra.js 1`): lệnh `add` đã hỗ trợ `--han <YYYY-MM-DD>` và lưu trường `due` trong `todos.json` (việc không hạn không có khóa `due`). Tệp chính là `todo.js`, dữ liệu cũ mẫu nằm tại `mau_du_lieu/todos_cu.json`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Chưa thêm lệnh `due`. Không thay đổi hành vi của `add` và `done` (khi chạy `done` trên việc có hạn phải giữ nguyên trường `due`). Việc không có trường `due` hoặc dữ liệu cũ phải in y hệt như bản trước, không sập và không in `undefined`.

Tiêu chí hoàn thành:
- Việc có hạn và không hạn cùng tồn tại: sau `node todo.js add "A" --han 2026-12-20` và `node todo.js add "B"`, chạy `node todo.js list` in `#1 [ ] A (hạn 2026-12-20)` và `#2 [ ] B`.
- Việc có hạn đã hoàn thành: sau `node todo.js done 1`, chạy `node todo.js list` in `#1 [x] A (hạn 2026-12-20)` và giữ nguyên trường `due` trong `todos.json`.
- Tương thích dữ liệu cũ: khi `todos.json` dùng dữ liệu từ `mau_du_lieu/todos_cu.json`, chạy `node todo.js list` in đúng 3 dòng cũ không kèm `(hạn ...)` và thoát mã 0.
- Bộ kiểm tra Bước 2: chạy `node todo.js list` cùng toàn bộ nhóm kiểm tra `kiem_tra.js 2` đều đạt 14/14.
```

## Bước 3

```text
Mục tiêu: Thêm lệnh `due [<ngày>]` vào `todo.js` để in các việc chưa xong có hạn nhỏ hơn hoặc bằng `<ngày>` (mặc định là ngày hôm nay của máy), xếp theo hạn tăng dần (cùng hạn thì số nhỏ trước) và đánh dấu quá hạn.

Bối cảnh: Bước 1 và Bước 2 đã hoàn thành và đạt 14/14 test (`kiem_tra.js 2`): `todo.js` đã có hàm kiểm tra ngày `isValidDate`, lệnh `add` hỗ trợ `--han <YYYY-MM-DD>` lưu trường `due`, và lệnh `list` hiển thị `(hạn <ngày>)` cho việc có hạn. Dữ liệu lưu trong `todos.json`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Lệnh `due` chỉ đọc, tuyệt đối không ghi `todos.json`. Không đưa `<ngày>` phải dùng ngày hôm nay theo giờ địa phương của máy (không dùng `toISOString` gây lệch UTC). Chỉ gắn `, quá hạn` cho việc có hạn nhỏ hơn hẳn `<ngày>` (hạn bằng `<ngày>` không gắn). Khi `<ngày>` sai định dạng hoặc không có thật phải in đúng một dòng lý do ra stderr và thoát mã 1. Giữ nguyên `add`, `list`, `done`.

Tiêu chí hoàn thành:
- Lọc, sắp xếp và gắn quá hạn: `node todo.js due 2026-12-20` chỉ in các việc chưa xong có `due <= 2026-12-20`, xếp theo `due` tăng dần rồi theo `id` tăng dần; việc có `due < 2026-12-20` in `#<id> [ ] <tên> (hạn <due>, quá hạn)`, việc bằng in `#<id> [ ] <tên> (hạn <due>)`.
- Loại việc đã xong và việc không có hạn: `node todo.js due 2026-12-31` không in việc có `done: true` hay việc không có trường `due`.
- Không có việc nào phù hợp: `node todo.js due 2026-12-01` (khi mọi hạn đều lớn hơn) in đúng `Không có việc đến hạn.` và thoát mã 0.
- Mặc định ngày hôm nay và chỉ đọc: `node todo.js due` lọc theo ngày hôm nay của máy và nội dung `todos.json` giữ nguyên không đổi.
- Ngày không hợp lệ: `node todo.js due 2026-13-40` và `node todo.js due abc` đều in đúng một dòng lý do ra stderr và thoát mã 1.
```
