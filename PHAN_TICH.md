# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | `price`: số nguyên không âm, đơn vị đồng; `percent`: số nguyên | Số nguyên là giá đã giảm, làm tròn xuống nghìn đồng và tối thiểu 1.000đ | Nếu `percent` nhỏ hơn 1 hoặc lớn hơn 90, ném `ValueError("Phần trăm giảm phải từ 1 đến 90.")`. Giá nhỏ vẫn trả về tối thiểu 1.000đ. |
| `apply_discount_in_place(prices, percent)` | `prices`: list số nguyên không âm; `percent`: số nguyên | `None`; các phần tử trong chính list được cập nhật | Với list không rỗng, phần trăm sai gây `ValueError` ở lần gọi `discounted_price` đầu tiên; không phần tử nào bị đổi. List rỗng trả `None`, không đổi list. |
| `discounted_copy(prices, percent)` | `prices`: list số nguyên không âm; `percent`: số nguyên | List mới chứa giá đã giảm theo thứ tự ban đầu; list đầu vào không đổi | Với list không rỗng, phần trăm sai gây `ValueError` ở lần gọi `discounted_price` đầu tiên; không trả kết quả và list đầu vào không đổi. List rỗng trả `[]`. |
| `total_after_discount(prices, percent)` | `prices`: list số nguyên không âm; `percent`: số nguyên | Số nguyên là tổng giá sau giảm; không tạo list | Với list không rỗng, phần trăm sai gây `ValueError` ở lần gọi `discounted_price` đầu tiên. List rỗng trả `0`. |

Với `discounted_price`, phần trăm hợp lệ là số nguyên từ 1 đến 90. Ba hàm xử lý list kiểm tra phần trăm thông qua `discounted_price` cho từng phần tử; vì vậy khi list rỗng không có lần kiểm tra nào và các hàm trả về kết quả rỗng/tổng 0 như trên.

## 2. Công thức làm tròn xuống đến nghìn đồng

Tính bằng số nguyên, không dùng số thực:

`giá_sau_giảm = max(1000, ((price * (100 - percent) // 100) // 1000) * 1000)`

Phép `//` chia lấy phần nguyên xuống. Chia cho 100 rồi cho 1000 tương đương lấy giá giảm sau đó bỏ phần dưới một nghìn đồng. Cuối cùng, `max` áp dụng giá sàn 1.000đ.

| Giá gốc | Giảm 15% | Sau làm tròn |
|---|---|---|
| 259.000 | `259000 * 85 // 100 = 220150` | `220000` |
| 99.000 | `99000 * 85 // 100 = 84150` | `84000` |
| 1.500 | `1500 * 85 // 100 = 1275` | `1000` |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

Các hình theo giả thiết `prices` ban đầu là list `L0 = [259000, 99000, 1490000, 1500]`.

### 2.2 `apply_discount_in_place(prices, percent)`

Sau khi gọi, chỉ có **1 list**; list đó được sửa trực tiếp. Tên `prices` ở bên gọi và tham số `prices` trong hàm cùng trỏ tới list đó:

```text
bên gọi: prices ─────┐
                     v
tham số prices ───> [220000, 84000, 1266000, 1000]  (L0, đã cập nhật)
```

### 2.3 `discounted_copy(prices, percent)`

Sau khi gọi và giữ kết quả trong biến `preview`, có **2 list**; `prices` trỏ list gốc, `preview` trỏ list mới:

```text
prices  ──> [259000, 99000, 1490000, 1500]  (L0, không đổi)
preview ──> [220000, 84000, 1266000, 1000]  (L1, list mới)
```

### 2.4 `total_after_discount(prices, percent)`

Sau khi gọi, có **1 list** (list đầu vào), không tạo list mới. `total` là số nguyên, không phải list:

```text
prices ──> [259000, 99000, 1490000, 1500]  (L0, không đổi)
total  ──> 1571000                          (số nguyên)
```

## 4. Độ phức tạp

Với `n` là số sản phẩm:

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | `O(1)` | `O(1)` |
| `apply_discount_in_place` | `O(n)` | `O(1)` |
| `discounted_copy` | `O(n)` | `O(n)` |
| `total_after_discount` | `O(n)` | `O(1)` |

Với 200.000 sản phẩm, chỉ `discounted_copy` tạo thêm list chứa 200.000 phần tử để hiển thị giá xem trước bên cạnh giá gốc. `apply_discount_in_place` cập nhật từng ô trong list có sẵn; `total_after_discount` chỉ giữ một biến tổng.

Vì sao màn hình "Áp dụng" không dùng `discounted_copy` rồi gán đè: `discounted_copy` sẽ cấp phát list mới gồm 200.000 phần tử, làm tăng bộ nhớ cần thiết trong khi màn hình áp dụng không cần giữ giá gốc. Ghi đè trực tiếp từng phần tử đáp ứng yêu cầu mà chỉ dùng bộ nhớ phụ `O(1)`.

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không

`discounted_price` kiểm tra `percent` ngay khi bắt đầu mỗi lần gọi. Với `n = 200.000` và phần trăm hợp lệ, `discounted_copy` gọi hàm này 200.000 lần nên phép kiểm tra cũng chạy 200.000 lần. Đây là số lần tuyến tính theo `n`, vì vậy không đổi độ phức tạp `O(n)` của `discounted_copy` (chỉ thêm hằng số công việc cho mỗi phần tử).

Nếu phần trăm sai, `apply_discount_in_place` không để lại list bị giảm giá một nửa: lần lặp đầu gọi `discounted_price`, hàm kiểm tra phần trăm trước khi trả giá, ném `ValueError` ngay, và phép gán phần tử chưa diễn ra. `discounted_copy` cũng lỗi ngay ở phần tử đầu tiên; list gốc không bị sửa.
