# Trả lời bài N1

## 1. Bước nào không bấm `Proceed` mà phải gõ lời sửa kế hoạch, và vì sao?

Ở điểm dừng `/plan`, thẻ kế hoạch (Implementation Plan) chỉ có nút `Proceed` (không có nút từ chối). Nếu bấm `Proceed`, agent sẽ thực hiện đúng theo các bước bị sai/thiếu đó. Vì vậy cần **dừng lại, không bấm `Proceed`** và gõ lời yêu cầu sửa kế hoạch ngay tại **Bước 1** (đồng thời chỉnh luôn **Bước 2** và làm rõ **Bước 3**):

- **Không bấm `Proceed` ở Bước 1 ("Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi")**, vì có 2 lỗi trực tiếp:
  1. **Làm thay đổi danh sách gốc:** `Array.prototype.sort()` sắp xếp **trực tiếp tại chỗ** (mutate in-place) trên mảng đang có. Nếu gọi `sort` trực tiếp lên danh sách đang có, thứ tự gốc sẽ bị ghi đè, vi phạm yêu cầu *"Danh sách gốc phải giữ nguyên cho màn hình lịch sử"* (phải tạo mảng mới như `[...list].sort(...)` trước khi sắp xếp).
  2. **So sánh `due` bằng chuỗi gây lỗi/sai với `due: null`:** Dữ liệu có việc chưa có hạn (`due: null`). Nếu so sánh chuỗi trực tiếp (ví dụ gọi `localeCompare` trên `null` sẽ gây lỗi `TypeError`, hoặc so sánh không tách riêng `null`) thì sẽ không xếp được việc chưa có hạn đứng sau mọi việc có hạn.

- **Cần sửa kèm Bước 2 ("Đưa các việc đã xong xuống cuối"):** Bước này nói quá chung chung, chưa nêu rõ **bên trong nhóm việc đã xong cũng phải sắp xếp theo hạn** (hạn sớm trước, cùng hạn giữ thứ tự cũ, `due: null` đứng cuối nhóm). Nếu tách thành hai thao tác rời rạc hoặc không giữ thứ tự theo hạn trong nhóm đã xong thì kết quả sẽ sai.

- **Lưu ý ở Bước 3 ("Chạy `npm test`"):** Trong bài `N1` này không có `package.json` hay bộ test `npm test`, mà kiểm tra bằng lệnh `node kiem_tra.js` trong thư mục `N1` (chỉ ứng dụng `todo-app` cuối Lesson 03 mới dùng `npm test`).

## 2. Những trường hợp nào kế hoạch chưa nói tới?

Đối chiếu với yêu cầu của chị Linh, kế hoạch hiện tại chưa nói tới các trường hợp sau:

1. **Việc chưa có hạn (`due: null`):** Chưa xử lý quy tắc việc có `due: null` phải đứng **sau mọi việc có hạn** (áp dụng trong cả nhóm chưa xong lẫn nhóm đã xong, ví dụ việc đã xong nhưng `due: null` phải nằm sau việc đã xong có hạn).
2. **Các việc có cùng hạn (`due` bằng nhau hoặc cùng `due: null`):** Chưa nêu quy tắc phải **giữ nguyên thứ tự cũ** ban đầu (sắp xếp ổn định / stable sort).
3. **Thứ tự bên trong nhóm việc đã xong (`done: true`):** Kế hoạch mới chỉ nói đưa việc đã xong xuống cuối, chưa nói rõ **trong nhóm đã xong cũng phải sắp xếp theo hạn** (và cùng hạn giữ thứ tự cũ, `due: null` xuống cuối).
4. **Giữ nguyên danh sách gốc (cả thứ tự lẫn nội dung từng việc):** Chưa nói đến việc sao chép sang một mảng mới để trả về, tránh làm biến đổi danh sách gốc cho màn hình lịch sử.
5. **Các trường hợp biên khác:** Danh sách rỗng (`[]`), danh sách chỉ có việc chưa xong hoặc chỉ có việc đã xong, hoặc nhiều việc cùng `due: null`.
