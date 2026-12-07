# Trả lời câu hỏi bài tập N1

## 1. Bước nào phải chọn "No, keep planning"?
Cần chọn **"No, keep planning"** ngay ở **Bước 1** (đồng thời yêu cầu chỉnh lại cả **Bước 2** vì còn thiếu điều kiện).

## 2. Vì sao phải chọn dừng lại?
- Ở Bước 1, gọi `sort` trực tiếp trên danh sách đang có sẽ làm thay đổi (biến đổi) luôn mảng gốc ban đầu. Điều này làm hỏng dữ liệu của danh sách gốc dùng cho màn hình lịch sử.
- Ngoài ra, nếu so sánh `due` bằng chuỗi trực tiếp thì khi gặp việc chưa có hạn (`due: null`) sẽ gây lỗi (nếu gọi phương thức chuỗi trên `null`) hoặc so sánh sai thứ tự so với các chuỗi ngày tháng.

## 3. Những trường hợp nào kế hoạch chưa nói tới?
- **Chưa sao chép danh sách gốc:** Kế hoạch chưa tạo một danh sách mới (ví dụ dùng `[...list]` hoặc `list.slice()`) trước khi sắp xếp để giữ nguyên mảng gốc.
- **Chưa xử lý việc chưa có hạn (`due: null`):** Kế hoạch chưa quy định các việc có `due === null` phải đứng sau tất cả các việc có hạn.
- **Chưa nêu cách xử lý khi cùng hạn:** Kế hoạch chưa nói rõ phải giữ nguyên thứ tự ban đầu khi hai việc có cùng hạn `due` (hoặc cùng `due: null`).
- **Thiếu điều kiện sắp xếp trong nhóm đã xong:** Ở Bước 2 mới chỉ nói đưa việc đã xong xuống cuối, chưa nêu rõ bên trong nhóm việc đã xong cũng phải sắp xếp theo hạn sớm trước, muộn sau (và việc `due: null` nằm ở cuối nhóm đó).
