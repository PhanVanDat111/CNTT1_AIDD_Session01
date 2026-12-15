# Trả lời N2: "Không có test nào lỗi"

## 1. Kết quả `npm test` trước và sau mỗi lần sửa

- **Trước khi sửa:**
  - Lệnh `npm test` chạy `node --test test/*.spec.js`.
  - Kết quả: `# tests 0`, `# pass 0`, `# fail 0` (mã thoát 0).

- **Sau lần sửa 1 (sửa `package.json` từ `test/*.spec.js` thành `test/*.test.js`):**
  - Kết quả: `# tests 4`, `# pass 3`, `# fail 1` (mã thoát 1).
  - Test `render.test.js` lỗi `TypeError: Cannot read properties of undefined (reading 'getFullYear')` vì `renderTitle(tasks, now)` trong `src/render.js` gọi `overdue(tasks)` mà quên truyền `now`.

- **Sau lần sửa 2 (sửa `src/render.js` thành `overdue(tasks, now)`):**
  - Kết quả: `# tests 4`, `# pass 4`, `# fail 0` (mã thoát 0).

## 2. Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận?

- **Đúng về mặt chữ:** Khi chạy `npm test` ban đầu, `package.json` cấu hình `node --test test/*.spec.js` trong khi các tệp test thực tế có đuôi `*.test.js` (`filters.test.js`, `render.test.js`, `tasks.test.js`). Do không khớp tên tệp nào, Node test runner báo `# tests 0` và `# fail 0` (exit code 0), tức là đúng thật không có test nào bị lỗi.
- **Không đủ để nhận:** Vì **chưa có test nào được chạy cả (`# tests 0`)**. Một vòng lặp kiểm tra chỉ có giá trị khi số test đã chạy khớp với số test của dự án (4 test trên 3 tệp). Nếu chỉ nhìn `# fail 0` mà không xem `# tests` trước, ta sẽ bỏ sót lỗi thật trong `src/render.js` (`overdue(tasks)` thiếu tham số `now`).
