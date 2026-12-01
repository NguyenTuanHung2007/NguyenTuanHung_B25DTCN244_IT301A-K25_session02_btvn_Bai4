# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | `price`: `int` (đồng); `percent`: `int` (1..90) | `int`: giá sau giảm làm tròn xuống nghìn đồng, tối thiểu `1000` | Bẫy 1 (`percent` ngoài 1..90): ném `ValueError("Phần trăm giảm phải từ 1 đến 90.")`. Bẫy 2 (99.000đ giảm 15%): `84000`. Bẫy 3 (1.500đ giảm 15%, hoặc giá < 1.000đ): `1000` |
| `apply_discount_in_place(prices, percent)` | `prices`: `list[int]`; `percent`: `int` | `None` (và sửa trực tiếp từng phần tử của `prices`) | Bẫy 1: ném `ValueError`. Bẫy 5: trả về `None` (không trả về list); với `[]` không làm gì và trả về `None` |
| `discounted_copy(prices, percent)` | `prices`: `list[int]`; `percent`: `int` | `list[int]` mới cùng thứ tự; `prices` giữ nguyên | Bẫy 1: ném `ValueError`. Bẫy 4: `prices` không bị thay đổi. Bẫy 5 (`[]`): trả về `[]` |
| `total_after_discount(prices, percent)` | `prices`: `list[int]`; `percent`: `int` | `int`: tổng giá sau giảm của mọi sản phẩm | Bẫy 1: ném `ValueError`. Bẫy 5 (`[]`): trả về `0` |

## 2. Công thức làm tròn xuống đến nghìn đồng

Công thức chỉ dùng phép tính số nguyên:

```python
rounded = (price * (100 - percent) // 100000) * 1000
result = max(1000, rounded)
```

Giải thích: nhân `price * (100 - percent)` rồi chia lấy phần nguyên cho `100000` (tức chia cho `100` để tính phần trăm và chia cho `1000` để bỏ 3 chữ số cuối), sau đó nhân lại `1000` để làm tròn xuống bội số của `1.000`, cuối cùng lấy `max(1000, rounded)` để đảm bảo giá sàn `1.000đ`.

Kiểm tra với `percent = 15` (`100 - percent = 85`):
- `259000`: `(259000 * 85 // 100000) * 1000 = (22015000 // 100000) * 1000 = 220 * 1000 = 220000`.
- `99000`: `(99000 * 85 // 100000) * 1000 = (8415000 // 100000) * 1000 = 84 * 1000 = 84000`.
- `1500`: `(1500 * 85 // 100000) * 1000 = (127500 // 100000) * 1000 = 1 * 1000 = 1000`.

## 3. Sơ đồ bộ nhớ của các hàm 2.2 đến 2.4

- **`apply_discount_in_place(prices, 15)`**: chỉ có **1 list** duy nhất trong bộ nhớ, giá trị bên trong bị ghi đè tại chỗ:

```text
prices ──▶ [220000, 84000, 1266000, 1000]
```

- **`preview = discounted_copy(prices, 15)`**: có **2 list** riêng biệt trong bộ nhớ; `prices` giữ nguyên, `preview` trỏ tới list mới:

```text
prices  ──▶ [259000, 99000, 1490000, 1500]
preview ──▶ [220000, 84000, 1266000, 1000]
```

- **`total = total_after_discount(prices, 15)`**: chỉ có **1 list** ban đầu trong bộ nhớ; `total` chỉ là một biến số nguyên đơn:

```text
prices ──▶ [259000, 99000, 1490000, 1500]
total  ──▶ 1571000  (int)
```

## 4. Kiểm tra `percent` trong `discounted_price`

- Với gian hàng `200.000` sản phẩm, phép kiểm tra `1 <= percent <= 90` trong `discounted_price` chạy **`200.000` lần** khi gọi `discounted_copy`.
- Phép kiểm tra này chỉ tốn `O(1)` mỗi lần gọi, nên tổng chi phí kiểm tra là `O(n)` — **không làm đổi Big-O** của hàm (vẫn là `O(n)`).
- Nếu `percent` sai và `prices` không rỗng, `apply_discount_in_place` **không** để lại list bị giảm giá một nửa: ngay ở vòng lặp đầu tiên (`i = 0`), lệnh gọi `discounted_price(prices[0], percent)` kiểm tra `percent` ở đầu hàm và ném `ValueError` ngay lập tức trước khi thực hiện phép gán `prices[0] = ...`, nên chưa phần tử nào bị sửa.

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | O(1) | O(1) |
| `apply_discount_in_place` | O(n) | O(1) |
| `discounted_copy` | O(n) | O(n) |
| `total_after_discount` | O(n) | O(1) |

- Với gian hàng `200.000` sản phẩm, chỉ có hàm `discounted_copy` tạo thêm `200.000` phần tử (list mới kích thước `n`).
- Màn hình "Áp dụng" không dùng lại `discounted_copy` rồi gán đè vì:
  1. Gọi `discounted_copy` sẽ tốn thêm bộ nhớ phụ `O(n)` (tạo thêm 200.000 phần tử không cần thiết).
  2. Gán đè biến cục bộ `prices = discounted_copy(prices, percent)` chỉ đổi tham chiếu của biến bên trong hàm chứ **không** thay đổi list gốc bên ngoài (caller vẫn giữ list cũ).
