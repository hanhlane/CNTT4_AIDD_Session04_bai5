# Yêu cầu cho lệnh `rename`

Họ tên: Nguyễn Văn Ánh
Lớp: K24-CNTT4

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` vào app Todo để đổi tên một việc đã có theo số thứ tự.

Bối cảnh: App Todo dòng lệnh chạy bằng Node 22 (JavaScript, chỉ dùng mô-đun có sẵn của Node). Tệp chạy chính là `todo.js` ở thư mục gốc của dự án, hiện có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong tệp `todos.json` nằm cùng thư mục với `todo.js`. Khi chạy `list`, mỗi việc được in theo dạng `#<số> [ ] <tên việc>` (chưa xong) hoặc `#<số> [x] <tên việc>` (đã xong). Khi lệnh lỗi, app dùng hàm `fail` in đúng một dòng lý do ra stderr và thoát mã 1.

Ràng buộc: Chỉ sửa tệp `todo.js`, không tạo tệp mới hay sửa tệp khác. Không cài thêm gói npm. Không thay đổi định dạng và cách lưu của `todos.json`. Giữ nguyên số của việc, trạng thái xong / chưa xong và không làm ảnh hưởng đến các việc khác. Tên mới hỗ trợ nhiều từ kể cả khi gõ không có dấu nháy. Ba lệnh cũ `add`, `list`, `done` phải hoạt động y như trước. Khi không làm được, in đúng một dòng lý do ra stderr, stdout rỗng, thoát mã 1 và giữ nguyên dữ liệu trong `todos.json`.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp" và #2 "Gửi lịch demo": chạy `node todo.js rename 1 "Đặt phòng họp lớn"` in `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp lớn` (mã thoát 0), sau đó `node todo.js list` in `#1 [ ] Đặt phòng họp lớn` và `#2 [ ] Gửi lịch demo`.
- Có việc #1 "A" đã đánh dấu xong bằng `done 1`: chạy `node todo.js rename 1 "A mới"` rồi `node todo.js list` in `#1 [x] A mới` (giữ nguyên trạng thái `[x]` và số `#1`).
- Tên mới nhiều từ không có dấu nháy: với việc #1 "A", chạy `node todo.js rename 1 Gửi lịch demo` rồi `node todo.js list` in `#1 [ ] Gửi lịch demo`.
- Số không hợp lệ hoặc không có trong danh sách: chạy `node todo.js rename abc X` và `node todo.js rename 99 X` đều in đúng một dòng lý do ra stderr, stdout rỗng, thoát mã 1 và giữ nguyên nội dung `todos.json`.
- Thiếu tên mới hoặc tên mới rỗng: chạy `node todo.js rename 1` và `node todo.js rename 1 "   "` đều in đúng một dòng lý do ra stderr, stdout rỗng, thoát mã 1 và giữ nguyên nội dung `todos.json`.
- Ba lệnh cũ giữ nguyên: chạy `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list` in lần lượt `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp`, `#1 [x] Đặt phòng họp`.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
