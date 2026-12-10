# Thiết kế: thêm "hạn của việc" cho app Todo

Họ tên: Đoàn Trung Nguyên
Lớp: HN-KS24-CNTT4

Đọc `HOP_DONG_V2.md` trước. Điền cả bốn mục. Mục 1 và 2 viết **trước khi giao bất cứ việc gì** cho agent.

## 1. Khung tổng cho cả tính năng

Khung này nói về tính năng nhìn từ xa (chưa tách bước). Tiêu chí hoàn thành 6 đến 10 gạch, mỗi gạch là một lệnh cộng kết quả mong đợi, phải có cả dữ liệu cũ và các trường hợp lỗi.

```text
Mục tiêu: Thêm tính năng quản lý hạn của việc cho app Todo gồm tùy chọn `--han <YYYY-MM-DD>` cho lệnh `add`, hiển thị hạn trong lệnh `list`, và lệnh mới `due [<ngày>]` lọc các việc đến hạn hoặc quá hạn.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chạy chính là `todo.js` ở thư mục gốc, hiện có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục với `todo.js`; dữ liệu cũ có các việc không có trường `due` (mẫu tại `mau_du_lieu/todos_cu.json`). Hợp đồng chi tiết nằm ở `HOP_DONG_V2.md`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không làm hỏng ba lệnh cũ `add`, `list`, `done` và phải tương thích hoàn toàn với dữ liệu `todos.json` cũ (không có trường `due`). Ngày luôn theo định dạng `YYYY-MM-DD` và phải có thật trên lịch. Lệnh `due` chỉ đọc, không ghi `todos.json`. Khi lỗi luôn in đúng một dòng lý do ra stderr, thoát mã 1 và giữ nguyên dữ liệu.

Tiêu chí hoàn thành:
- Thêm việc có hạn: `node todo.js add "Đặt phòng họp" --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` và lưu `due: "2026-12-20"` trong `todos.json`.
- Thêm việc không có hạn: `node todo.js add "Gửi lịch demo"` in `Đã thêm #2: Gửi lịch demo` và không có trường `due` trong `todos.json`.
- Ngày sai hoặc thiếu giá trị sau `--han`: `node todo.js add "A" --han 20-12-2026`, `node todo.js add "A" --han 2026-02-30` và `node todo.js add "A" --han` đều in đúng 1 dòng lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Hiển thị hạn trong `list`: `node todo.js list` in `#1 [ ] Đặt phòng họp (hạn 2026-12-20)` cho việc có hạn và `#2 [ ] Gửi lịch demo` cho việc không hạn.
- Tương thích dữ liệu cũ: khi `todos.json` là bản sao của `mau_du_lieu/todos_cu.json`, `node todo.js list` in đúng 3 việc cũ không lỗi và không tự thêm `(hạn ...)`.
- Lệnh `due` lọc và xếp thứ tự: `node todo.js due 2026-12-20` chỉ in các việc chưa xong có hạn `<= 2026-12-20`, xếp theo hạn tăng dần (cùng hạn thì số nhỏ trước), việc có hạn `< 2026-12-20` có thêm `, quá hạn`.
- Lệnh `due` mặc định hôm nay và trường hợp rỗng: `node todo.js due` dùng ngày hôm nay của máy; khi không có việc phù hợp thì in `Không có việc đến hạn.` và thoát mã 0, không sửa `todos.json`.
- Lệnh `due` với ngày sai: `node todo.js due 2026-13-40` và `node todo.js due abc` đều in đúng 1 dòng lý do ra stderr và thoát mã 1.
```

## 2. Chia thành ba bước

Mỗi bước phải: (a) làm xong thì app **vẫn chạy được** và kiểm được ngay, (b) nhỏ đủ để đọc hết diff trong vài phút, (c) có lệnh kiểm riêng. Bước sau dựa trên bước trước.

| Bước | Việc làm | Lệnh kiểm (nêu kết quả mong đợi) | Vì sao đặt ở thứ tự này |
|---|---|---|---|
| 1 | Mở rộng lệnh `add` hỗ trợ `--han <YYYY-MM-DD>` ở cuối lệnh, kiểm tra ngày hợp lệ trên lịch và lưu trường `due` vào `todos.json` | `node kiem_tra.js 1` đạt 10/10; `node todo.js add "A" --han 2026-12-20` in `Đã thêm #1: A (hạn 2026-12-20)` | Phải tạo và lưu được trường `due` hợp lệ trước thì các bước đọc/lọc hạn phía sau mới có dữ liệu chuẩn để hoạt động |
| 2 | Cập nhật lệnh `list` hiển thị `(hạn <ngày>)` cho việc có `due`, giữ nguyên việc không có `due` và dữ liệu cũ | `node kiem_tra.js 2` đạt 14/14; `node todo.js list` trên `todos_cu.json` in y như bản lưu cũ | Tách riêng hiển thị khỏi logic lọc `due` giúp diff nhỏ, dễ kiểm chứng tương thích ngược với dữ liệu cũ |
| 3 | Thêm lệnh `due [<ngày>]` lọc việc chưa xong có hạn `<= <ngày>`, sắp xếp theo hạn rồi theo `id`, gắn `, quá hạn`, chỉ đọc | `node kiem_tra.js 3` đạt 20/20; `node todo.js due 2026-12-20` in đúng thứ tự và nhãn quá hạn | Là bước tổng hợp sử dụng hàm kiểm tra ngày từ Bước 1 và dữ liệu `due` đã ổn định sau Bước 2 |

## 3. Cách giao cho Antigravity cho từng bước

Với mỗi bước chọn **chế độ** (Fast hay Planning) và **mức hỏi trước** (xin duyệt từng lệnh, duyệt từng thay đổi tệp), kèm lý do ngắn. Bước nào dễ lệch hơn thì cần duyệt kỹ hơn.

| Bước | Chế độ | Mức hỏi trước | Lý do |
|---|---|---|---|
| 1 | Fast | Hỏi trước khi chạy lệnh terminal và thay đổi tệp | Phạm vi gọn trong `add` và hàm kiểm tra ngày; hỏi trước để kiểm kỹ logic validate ngày thật (`2026-02-30`) và tránh sửa nhầm tệp khác |
| 2 | Fast | Hỏi trước khi chạy lệnh terminal và thay đổi tệp | Thay đổi rất nhỏ trong `list`; duyệt từng diff giúp bảo đảm không ảnh hưởng dữ liệu cũ không có `due` |
| 3 | Planning (hoặc Fast kèm duyệt kỹ) | Hỏi trước mọi lệnh terminal và thay đổi tệp | Logic lệnh `due` phức tạp nhất (nhiều điều kiện lọc, sắp xếp 2 tiêu chí, nhãn `, quá hạn`, lấy ngày hôm nay theo giờ máy và chỉ đọc) |

## 4. Rủi ro đoán trước

Ghi **ít nhất 4 chỗ** bạn đoán agent dễ làm sai hoặc làm thừa trong tính năng này, và cách bạn sẽ phát hiện từng chỗ (lệnh nào, thấy gì). Cuối bài, bạn so với thực tế ở `TONG_KET.md`.

| Chỗ dễ sai | Vì sao tôi đoán vậy | Cách phát hiện (lệnh và kết quả) |
|---|---|---|
| Kiểm tra ngày chỉ dùng regex hoặc `new Date('2026-02-30')` không chặn ngày giả | Trong JavaScript, `new Date('2026-02-30')` tự cuộn sang tháng 3 thay vì báo `Invalid Date` | Chạy `node todo.js add "A" --han 2026-02-30` và `node kiem_tra.js 1`; nếu không thoát mã 1 là sai |
| Gán `due: null` hoặc `due: undefined` cho việc không có `--han` | Agent hay chuẩn hóa object cố định có sẵn key `due` cho mọi task | Chạy `node kiem_tra.js 1` (tình huống `!('due' in ds[1])`) và kiểm tra nội dung `todos.json` |
| Lấy ngày hôm nay bằng `toISOString().slice(0, 10)` bị lệch múi giờ UTC | `toISOString()` trả ngày theo UTC, buổi sáng sớm ở Việt Nam (UTC+7) có thể lệch 1 ngày so với ngày máy | Đọc `git diff todo.js` kiểm tra cách tính `homNay()` (phải dùng `getFullYear/getMonth/getDate` giờ local) và chạy `node todo.js due` |
| Lệnh `due` quên loại việc đã xong, quên loại việc không hạn, hoặc gắn `, quá hạn` cả cho việc đúng hạn (`===`) | Nhiều điều kiện biên gần nhau dễ nhầm `<` với `<=` | Chạy `node kiem_tra.js 3` và chạy thật `node todo.js due 2026-12-20` xem việc hạn `2026-12-20` có bị gắn nhầm `, quá hạn` không |
| Tự ý sửa thêm tệp ngoài `todo.js` hoặc sửa định dạng dòng cũ trong `list` | Agent thường muốn cập nhật thêm `HOP_DONG.md` / `README.md` hoặc in `(hạn undefined)` với dữ liệu cũ | Chạy `git status --short`, `git diff --stat` và `git diff --no-index ../ban_luu_bK.txt ../ban_sau_bK.txt` |
