# Trả lời N1: Sắp xếp việc theo hạn, đọc kế hoạch trước

## 1. Bước không bấm Proceed mà phải gõ lời sửa kế hoạch

**Bước 1:** "Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi."

**Lý do không bấm Proceed:**
- `Array.prototype.sort()` làm thay đổi trực tiếp mảng gốc (`tasks`). Trong khi yêu cầu của chị Linh là **danh sách gốc phải giữ nguyên** cho màn hình lịch sử. Nếu gọi `sort` trực tiếp trên danh sách đang có, thứ tự ban đầu của `tasks` sẽ bị ghi đè mất. Cần phải tạo một bản sao của mảng (ví dụ `[...list].sort(...)`) trước khi sắp xếp.
- Ngoài ra, kế hoạch nói "so sánh `due` bằng chuỗi" nhưng lại không xử lý trường hợp `due` là `null` (nếu so sánh chuỗi trực tiếp với `null`, JavaScript sẽ ép kiểu hoặc cho kết quả sai thứ tự).

## 2. Trường hợp kế hoạch chưa nói tới

Kế hoạch chưa đề cập đến các trường hợp sau:
1. **Việc chưa có hạn (`due: null`):** Quy tắc yêu cầu việc chưa có hạn phải đứng sau mọi việc có hạn (trong cùng nhóm chưa xong hoặc đã xong).
2. **Việc có cùng hạn (`a.due === b.due`):** Cần giữ nguyên thứ tự cũ (stable sort).
3. **Thứ tự sắp xếp trong nhóm việc đã xong (`done: true`):** Khi đưa các việc đã xong xuống cuối, trong nhóm đã xong cũng phải tiếp tục sắp xếp theo hạn (hạn sớm trước, `due: null` đứng sau).
4. **Danh sách rỗng hoặc mảng gốc không bị biến đổi:** Không làm thay đổi mảng đầu vào `list` hay từng phần tử bên trong.
