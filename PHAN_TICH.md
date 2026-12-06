# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng | Input | Output thường | Bẫy / kết quả khi sai |
|---|---|---|---|
| Xem quầy | Không có | In từng thuốc theo thứ tự, đánh số từ 1; in `Đang lưu <size>/<capacity> ô, đã chép <copies> lần`. | Chỉ đọc `size` phần tử, không coi ô `None` là thuốc. |
| Nhập thuốc | Mã, tên, số hộp (chuỗi) | Mã đã có (không phân biệt hoa thường): cộng hộp, in `Đã cộng thêm <mã>: còn <n> hộp.`. Mã mới: thêm cuối, in `Đã thêm mới <mã>: còn <n> hộp.` | Mã không đúng `LC` và 3 chữ số: `Lỗi: Mã thuốc phải có dạng LC và 3 chữ số`. Số hộp không phải số nguyên dương: `Lỗi: Số hộp phải là số nguyên dương`. Tên trống với mã mới: `Lỗi: Tên thuốc không được để trống`. Dữ liệu không hợp lệ không làm thay đổi quầy; tên trống được bỏ qua nếu mã đã tồn tại. |
| Tra cứu | Mã thuốc | Tìm không phân biệt hoa thường; in `Vị trí <i>: <tên>, còn <n> hộp (so sánh <k> mã).` | Mã không có: `Không có thuốc này (so sánh <k> mã).` |
| Bán thuốc | Mã thuốc, số hộp (chuỗi) | Trừ số hộp vừa bán, in số hộp còn lại. | Mã không có: `Lỗi: Không có thuốc <MÃ>`. Số hộp không phải số nguyên dương: `Lỗi: Số hộp phải là số nguyên dương`. Bán quá số lượng: `Lỗi: Không đủ hàng: còn <n> hộp`. Mọi lỗi giữ nguyên số lượng. |
| Thoát | Lựa chọn `5` | `Đã đóng quầy. Chúc sức khỏe!` | Lựa chọn khác `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`; menu tiếp tục hiện. |

## 2. Luồng chương trình

1. Tạo quầy từ `make_shelf()`, sau đó lặp: in menu và nhận lựa chọn.
2. Với `1`, in các thuốc trong `items()` rồi thống kê size, capacity, copies.
3. Với `2` hoặc `4`, nhận dữ liệu, gọi hàm nghiệp vụ. Hàm kiểm tra trước khi cập nhật; lỗi được in thành `Lỗi: ...` và vòng lặp tiếp tục.
4. Với `3`, đặt `checks` về 0, gọi `find`, rồi in kết quả và số mã đã so sánh.
5. Với lựa chọn không hợp lệ, in thông báo yêu cầu; với `5`, in lời chào và kết thúc.

## 3. Mảng động khi thêm 1 đến 9 thuốc

| Lần thêm | size | capacity | copies tích lũy |
|---:|---:|---:|---:|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 2 | 1 |
| 3 | 3 | 4 | 3 |
| 4 | 4 | 4 | 3 |
| 5 | 5 | 8 | 7 |
| 6 | 6 | 8 | 7 |
| 7 | 7 | 8 | 7 |
| 8 | 8 | 8 | 7 |
| 9 | 9 | 16 | 15 |

Khi capacity tăng gấp đôi, số phần tử được chép là các lũy thừa của 2: `1 + 2 + 4 + ... + 2^k`. Với `n` lần thêm, tổng số lần chép nhỏ hơn `2n`, nên tổng chi phí chép là `O(n)` (chính xác phụ thuộc vào capacity cuối). Vì vậy mỗi lần thêm có chi phí trung bình/amortized `O(1)`, dù riêng lần cần đổi vùng mất `O(n)`.

## 4. Tìm theo mã và Big-O

`find` duyệt tuyến tính và dừng khi gặp mã đầu tiên: mã ở đầu cần 1 so sánh; mã ở cuối cần `n`; mã không có cần `n`.

| Thao tác | Big-O | Lý do |
|---|---|---|
| `append`, không đổi vùng | `O(1)` | Gán phần tử vào ô kế tiếp và tăng size. |
| `append`, đổi vùng | `O(n)` | Chép `n` thuốc sang vùng mới rồi thêm thuốc. |
| `append`, tính trung bình/amortized | `O(1)` | Gấp đôi capacity làm tổng số lần chép sau `n` lần thêm là `O(n)`. |
| `find` | `O(n)` | Trong trường hợp xấu phải so sánh toàn bộ `n` mã. |
| `items` | `O(n)` | Tạo danh sách kết quả gồm `n` thuốc đang lưu. |
