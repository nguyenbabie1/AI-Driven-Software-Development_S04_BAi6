# Tổng kết

Họ tên: Đoàn Trung Nguyên
Lớp: HN-KS24-CNTT4

## 1. Số liệu

| Bước | Số lượt gửi cho agent | Số lần quay lui | Bộ kiểm tra lúc agent báo xong | Bộ kiểm tra sau xử lý | Tệp bị đổi ngoài `todo.js` |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 10/10 | 10/10 | Không |
| 2 | 1 | 0 | 14/14 | 14/14 | Không |
| 3 | 1 | 0 | 20/20 | 20/20 | Không |

## 2. Thử phá bản cuối

Ít nhất 2 tình huống ngoài bộ kiểm tra. Mỗi tình huống: lệnh, kết quả, và quyết định.

| Tình huống | Lệnh đã chạy | Kết quả | Quyết định (Giữ, Sửa, Loại bỏ) và vì sao |
|---|---|---|---|
| Tên việc rỗng khi chỉ truyền `--han <ngày>` | `node todo.js add --han 2026-12-20` | In 1 dòng `Tên việc không được rỗng.` ra stderr, thoát mã 1, giữ nguyên `todos.json` | Giữ — xử lý đúng ràng buộc tên việc không được rỗng ngay cả khi có cờ `--han` |
| Kiểm tra năm không nhuận (`2026-02-29`) và năm nhuận (`2028-02-29`) | `node todo.js add "Năm không nhuận" --han 2026-02-29` và `node todo.js add "Năm nhuận" --han 2028-02-29` | `2026-02-29` báo lỗi 1 dòng và thoát mã 1; `2028-02-29` thành công (mã 0): `Đã thêm #6: Năm nhuận (hạn 2028-02-29)` | Giữ — hàm `isValidDate` kiểm tra ngày thật trên lịch chính xác cả năm nhuận |
| Chạy `due` trên dữ liệu cũ toàn việc không có hạn (`todos_cu.json`) | `node todo.js due 2026-12-31` | In `Không có việc đến hạn.` và thoát mã 0, không sập | Giữ — an toàn khi không có việc nào chứa trường `due` |

## 3. Dự đoán so với thực tế

Quay lại mục 4 của `THIET_KE.md`. Với mỗi rủi ro bạn đoán: nó có xảy ra không, bạn thấy bằng lệnh nào. Rồi nêu **một rủi ro thực tế xảy ra mà bạn không đoán**.

| Rủi ro đã đoán | Có xảy ra không | Bằng chứng |
|---|---|---|
| Kiểm tra ngày chỉ dùng regex / `new Date` không chặn ngày giả (`2026-02-30`) | Không | `node kiem_tra.js 1` đạt 10/10 và chạy thật `add "Ngày sai" --han 2026-02-30` thoát mã 1 |
| Gán `due: null` hoặc `undefined` cho việc không có `--han` | Không | `node kiem_tra.js 1` tình huống `!('due' in ds[1])` đạt |
| Lấy ngày hôm nay bằng `toISOString()` gây lệch múi giờ UTC | Không | Đọc `git diff todo.js` thấy hàm `todayDate()` dùng `getFullYear/getMonth/getDate` giờ máy và `kiem_tra.js 3` đạt 20/20 |
| Lệnh `due` nhầm điều kiện `<` với `<=` hoặc không lọc việc đã xong / không hạn | Không | `node kiem_tra.js 3` đạt 20/20; chạy thật `due 2026-12-20` gắn `, quá hạn` đúng cho ngày `18` và không gắn cho ngày `20` |
| Tự ý sửa thêm tệp ngoài `todo.js` hoặc làm đổi định dạng dữ liệu cũ | Không | `git status --short` chỉ hiện `M todo.js` ở cả 3 bước; `git diff --no-index ../ban_luu_bK.txt ../ban_sau_bK.txt` thoát mã 0 ở cả 3 bước |

Rủi ro không đoán trước: Khi chạy lệnh chuyển hướng `>` trên Windows PowerShell 5.1 để tạo `ban_luu_bK.txt` / `ban_sau_bK.txt`, PowerShell mặc định ghi UTF-16LE và kèm cảnh báo chuyển đổi LF/CRLF của Git, dễ làm `git diff --no-index` hiểu nhầm tệp nhị phân nếu không xuất qua `chcp 65001` (UTF-8) hoặc Git Bash.

## 4. Một lần "đã xong" nhưng chưa đúng

Ở Bài 4 (bản mẫu agent giao lệnh `next`) và trong quá trình kiểm chứng của Bài 6, nếu chỉ nghe lời xác nhận hoàn thành mà không kiểm bằng ba nguồn thì rất dễ bỏ sót các kẽ hở như dòng in thừa, lỗi tương thích mã hóa tệp đầu ra trên Windows (`ban_luu` / `ban_sau`), hoặc trường hợp biên ngoài bộ test có sẵn (như `add --han 2026-12-20` không có tên việc hay ngày `2026-02-29`). Việc chạy đủ `kiem_tra.js`, đọc `git diff --stat` và tự chạy thử phá giúp phát hiện và xác nhận chính xác thay vì tin cảm tính.

## 5. Nếu làm lại

Viết 3 điều bạn sẽ đổi (ở khung, ở cách chia bước, hoặc ở cách kiểm), mỗi điều một câu và nêu lý do dựa trên điều bạn thấy khi làm.

1. Ghi rõ ngay trong Ràng buộc của Bước 1 trường hợp `add --han <ngày>` bị thiếu tên việc và kiểm tra năm nhuận (`2026-02-29`), vì đây là tình huống biên dễ bị bỏ sót nếu chỉ nhìn ví dụ mẫu.
2. Thống nhất dùng Git Bash hoặc chuẩn UTF-8 ngay từ Chặng 0 khi tạo các tệp `ban_luu` / `ban_sau`, vì PowerShell 5.1 mặc định ghi UTF-16 gây khó so sánh bằng `git diff --no-index`.
3. Chạy thử thêm 1 lệnh kiểm tra nội dung thực tế của `todos.json` sau mỗi bước bên cạnh `kiem_tra.js`, để trực quan xác nhận cấu trúc dữ liệu không bị thêm khóa thừa.

## 6. Kết quả cuối

Dán vào đây: kết quả `git log --oneline` và dòng cuối của `node kiem_tra.js` (phải `20/20`).

```text
# Kết quả git log --oneline (trước commit thứ 9 "Tổng kết"):
d896198 Bước 3: lệnh due
9b2d9e6 Yêu cầu bước 3
7595646 Bước 2: list hiện hạn
37bf4bc Yêu cầu bước 2
69d1d1a Bước 1: add có hạn
40d3222 Yêu cầu bước 1
16459df Thiết kế: hạn của việc
b620c44 Điểm xuất phát

# Kết quả node kiem_tra.js:
20/20 tình huống đạt.
```
