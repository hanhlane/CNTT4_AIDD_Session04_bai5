# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: Nguyễn Văn Ánh
- Lớp: K24-CNTT4
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (hỏi trước khi chạy lệnh terminal và sửa tệp)
- Ngày làm: 10/12/2026

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | 9/9 đạt; tình huống hỏng (nếu có): Không có |
| Diff | `git status --short`, `git diff --stat` | Agent đã đụng các tệp: chỉ 1 tệp `todo.js` (+16/-2 dòng), không tạo tệp mới hay sửa tệp khác |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`, `node todo.js list` | `rename` in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`; `list` in `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách` |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Chỉ thay đổi đúng 1 dòng của việc #2 (`-#2 [ ] Gửi lịch demo` thành `+#2 [ ] Gửi lịch demo cho khách`), dòng việc #1 giữ nguyên |

## 2. Quyết định (Chặng 7)

Mỗi điều đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Thêm hàm `rename(args)`, đăng ký vào `commands` và cập nhật dòng `Cách dùng` trong `todo.js` | Giữ | Đạt 9/9 tình huống của `node kiem_tra.js`, chỉ sửa duy nhất `todo.js` (+16/-2 dòng), dùng sẵn `load`, `save`, `fail` nên không có mã thừa |
| Không thấy chỗ hỏng | Giữ | `git status --short` chỉ hiện `M todo.js` (không có tệp thừa), `git diff --no-index ../ban_luu.txt ../ban_sau.txt` chỉ đổi đúng tên việc #2 và giữ nguyên việc #1 |

## 3. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 9/9
- Bộ kiểm tra sau khi em xử lý: 9/9
- Agent có sửa tệp nào ngoài `todo.js` không: Không
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): Không
