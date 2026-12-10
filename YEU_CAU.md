# Yêu cầu cho lệnh `undone`

Họ tên: Bùi Thái Sơn
Lớp: CNTT2

Trong thư mục này còn có: `todo.js` (app hiện tại, chạy thử để biết app in ra gì), `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác) và `kiem_khung.js` (công cụ kiểm hình thức khung).

Chạy thử (không bắt buộc): `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list`, và thử `node todo.js done abc` để xem một thông báo lỗi trông thế nào.

Nhiệm vụ: viết khung bốn phần cho lệnh mới `undone <số>`, dựa trên `HOP_DONG.md` (hợp đồng app Todo hiện tại) và mục "Việc cần làm" bên dưới. Chỉ viết, chưa giao cho agent (việc giao là Bài 3).

## Việc cần làm (đề bài)

Thêm lệnh `undone <số>`: mở lại một việc đã đánh dấu xong, để nó trở lại chưa xong.

- Làm được: in `Đã mở lại #<số>: <tên việc>`, việc đó trở lại `[ ]` khi `list`.
- Chỉ đổi đúng việc được chỉ định, các việc khác giữ nguyên.
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: thiếu số, số không hợp lệ (ví dụ `abc`), số không có trong danh sách, việc đó chưa xong.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi tên hay đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành từ 4 đến 6 gạch, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi (nhớ có cả trường hợp lỗi và lệnh cũ).

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo, mở lại một việc đã đánh dấu xong để nó trở lại chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục, mỗi việc có `id`, `title`, `done`. Khi `list`, mỗi việc in một dòng dạng `#<số> [ ] <tên>` (chưa xong) hoặc `#<số> [x] <tên>` (đã xong). Lệnh `done <số>` in `Đã xong #<số>: <tên việc>` khi làm được.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi tên hay đổi cách lưu của `todos.json`. Lệnh `undone` chỉ đổi đúng việc được chỉ định, các việc khác giữ nguyên. Khi lệnh không làm được phải in một dòng nêu lý do, thoát mã 1 và giữ nguyên dữ liệu. Ba lệnh cũ `add`, `list`, `done` giữ nguyên.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp" đã `done 1`: `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp` và `node todo.js list` in `#1 [ ] Đặt phòng họp`.
- Có việc #1 đã xong và #2 chưa xong: `node todo.js undone 1` chỉ đổi #1, `node todo.js list` vẫn in `#2 [ ] <tên việc #2>` như cũ.
- Thiếu số hoặc số không hợp lệ: `node todo.js undone` và `node todo.js undone abc` mỗi lệnh in một dòng nêu lý do và thoát mã 1.
- Số không có trong danh sách hoặc việc chưa xong: `node todo.js undone 99` và `node todo.js undone 2` (khi #2 đang `[ ]`) mỗi lệnh in một dòng nêu lý do và thoát mã 1.
- Sau khi `node todo.js undone abc` thất bại, nội dung `todos.json` không đổi.
- Ba lệnh cũ: `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` in đúng như trước.
```

## Tự kiểm

- [ ] Chạy `node kiem_khung.js YEU_CAU.md 4 6`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mục tiêu chỉ một việc.
- [ ] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [ ] Ràng buộc nêu rõ cái gì không được đụng tới.
- [ ] Mỗi tiêu chí là một lệnh gõ được cộng với kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [ ] Đủ bốn trường hợp lỗi và cả lệnh cũ.
