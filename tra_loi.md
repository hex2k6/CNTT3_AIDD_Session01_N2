# Kết quả npm test

## Trước khi sửa

Chạy `npm test` trong `starter/todo-app` (qua `npm.cmd` của Node): `# tests 0`, `# pass 0`, `# fail 0`. Lệnh vẫn thoát thành công vì Node không tìm thấy tệp nào khớp mẫu `test/*.spec.js`.

## Sau khi sửa

Chạy `npm test`: `# tests 4`, `# pass 4`, `# fail 0`.

## Vì sao câu của agent đúng nhưng chưa đủ

“Không có test nào lỗi” là đúng theo nghĩa bộ test không báo lỗi: trước khi sửa, Node chạy thành công nhưng tìm được 0 test, nên `fail` là 0. Tuy nhiên, kết quả đó không chứng minh tính năng đúng vì chưa có test nào được thực thi. Cần đọc cả số `tests` và `pass`; yêu cầu ở đây là chạy đủ 4 test, và sau sửa cả 4 đều qua. Script ban đầu tìm `*.spec.js` trong khi các test có tên `*.test.js`. Ngoài ra, `renderTitle` không chuyển `now` cho `overdue`, nên sau khi test được tìm thấy cũng cần sửa hàm để tiêu đề đếm đúng tại thời điểm được truyền vào.
