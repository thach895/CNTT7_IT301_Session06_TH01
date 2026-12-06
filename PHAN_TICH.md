# Phân tích lỗi: bảng giá cước theo km

## 1. last() với bảng 4 mức

Với 4 mức giá, `last()` hiện gọi `get(size())`, tức `get(4)`. Chỉ số hợp lệ chỉ từ 0 đến 3, nên chỉ số 4 không hợp lệ. Sửa thành `get(size() - 1)`, tức `get(3)`, để lấy mức cuối.

## 2. Điều kiện trong _check; vì sao lỗi là list index out of range

Điều kiện hiện tại loại chỉ số âm và chỉ số lớn hơn `size()`, nên cho qua từ 0 đến `size()` (bao gồm cả `size()`). Đặc tả chỉ cho phép từ 0 đến `size() - 1`; do đó `size()` bị cho qua sai. Với bảng 4 mức, `get(4)` qua `_check` rồi truy cập list ở chỉ số 4, khiến Python phát sinh `IndexError: list index out of range` trước khi lớp có thể đưa ra thông báo theo đặc tả. Sửa điều kiện thành `i < 0 or i >= self.size()`.

| Chỉ số | Đặc tả | _check của mã hiện tại |
|---|---|---|
| -1 | Không hợp lệ | Báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` |
| 3 | Hợp lệ | Cho qua |
| 4 | Không hợp lệ | Cho qua sai; truy cập list gây `IndexError: list index out of range` |

## 3. _data và size() sau set(1, 11000)

Với dữ liệu ban đầu `[12000, 10000, 9000, 8000]`, mã hiện tại dùng `insert(1, 11000)`, nên `_data` thành `[12000, 11000, 10000, 9000, 8000]` và `size()` thành 5. `insert` chèn phần tử mới thay vì thay phần tử cũ; nó dịch 3 tham chiếu ở các chỉ số 1 đến 3 sang phải. Chi phí dịch là O(n − i), thuộc O(n).

## 4. Big-O sau khi sửa

Với list Python:

| Thao tác | Big-O |
|---|---|
| get | O(1) |
| set | O(1) |
| size | O(1) |
| last | O(1) |

## 5. Vì sao không đọc thẳng _data

Các màn hình nên chỉ gọi `last()` thay vì đọc `table._data[-1]`. `_data` là chi tiết triển khai riêng (được biểu thị bằng dấu gạch dưới), không thuộc giao diện ADT; phụ thuộc trực tiếp vào nó làm các nơi gọi bị ràng buộc với cấu trúc nội bộ và có thể hỏng khi cách cài đặt thay đổi. `last()` cung cấp đúng ý nghĩa nghiệp vụ và giữ việc truy cập bảng giá qua giao diện đã đặc tả.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Bảng một mức `[15000]`; gọi `last()` | Trả về `15000`; `size()` là 1 | Đúng |
| Bảng `[12000, 10000, 9000, 8000]`; gọi `get(size())` hoặc `set(size(), 7000)` | Cả hai báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` | Đúng |
| Bảng `[12000, 10000, 9000, 8000]`; gọi `get(-1)` hoặc `set(-1, 7000)` | Cả hai báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` | Đúng |
| Bảng `[12000, 10000, 9000, 8000]`; gọi `set(3, 7500)` | Bảng thành `[12000, 10000, 9000, 7500]`, `size()` vẫn là 4 | Đúng |
