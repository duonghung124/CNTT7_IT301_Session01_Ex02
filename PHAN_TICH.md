# Phân tích lỗi: đếm số bước trong báo cáo doanh thu

## 1. Các dòng lệnh của total_revenue và số lần chạy

| Dòng lệnh | Số lần chạy với n đơn |
|---|---|
| `total = 0` | 1 |
| `total += order["amount"]` | n |
| `return total, steps` | 1 |

Tổng số bước: f(n) = n + 2.

Mã cũ chỉ tăng steps một lần ở ngoài vòng lặp, tương ứng với bước return; chưa tính khởi tạo và các lần cộng doanh thu.

## 2. Vị trí đúng của steps += 1

Ngoài vòng lặp, lệnh chỉ chạy một lần dù n bằng 10 hay 1.000. Cần đặt một lệnh tăng steps ngay sau dòng cộng doanh thu trong thân vòng lặp để đếm đủ n lần. Đếm thêm khởi tạo và return, mỗi dòng một bước.

## 3. Số bước của count_big_orders: f(n, k)

Dòng khởi tạo count chạy 1 lần. Dòng if chạy n lần, dù điều kiện đúng hay sai. Dòng count += 1 chạy k lần nếu có k đơn lớn. Dòng return chạy 1 lần.

Vậy f(n, k) = n + k + 2.

## 4. Số bước nhỏ nhất và lớn nhất với 1.000 đơn

| Trường hợp | Khi nào | Số bước |
|---|---|---|
| Nhỏ nhất | Không có đơn lớn (k = 0) | 1002 |
| Lớn nhất | Tất cả đơn đều lớn (k = 1000) | 2002 |

## 5. Dòng điều kiện sai

Đơn đúng 500.000đ vẫn được tính là đơn lớn. Điều kiện cũ dùng dấu > nên bỏ sót đơn bằng ngưỡng. Cần dùng `order["amount"] >= threshold`.

## 6. Rút gọn Big-O

- total_revenue: n + 2 → O(n).
- count_big_orders: trường hợp xấu nhất 2n + 2 → O(n).

Bỏ hằng số cộng và hệ số nhân. Hai hàm đều có số bước tăng tuyến tính theo n, dù số bước cụ thể khác nhau.

## 7. Số bước khi tăng từ 1.000 lên 10.000 đơn

Với 1.000 đơn: 1000 + 2 = 1002 bước.

Với 10.000 đơn: 10000 + 2 = 10002 bước.

Tỉ lệ: 10002 / 1002 ≈ 9,98 lần, tức khoảng 10 lần.
