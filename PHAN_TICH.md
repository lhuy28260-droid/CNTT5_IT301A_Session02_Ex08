# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

Với 7 đơn và 3 đơn mỗi trang, `7 // 3` bằng `2`. Phép chia lấy nguyên cắt bỏ phần dư (1 đơn lẻ ở cuối) nên bị thiếu mất 1 trang chứa đơn `DH8001`.

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên chỉ dùng phép tính số nguyên:

```text
(n_orders + size - 1) // size   (nếu n_orders <= 0 hoặc size <= 0 thì trả về 0)
```

Kiểm tra với `size = 3`:
- 6 đơn: `(6 + 3 - 1) // 3 = 8 // 3 = 2` (đúng)
- 7 đơn: `(7 + 3 - 1) // 3 = 9 // 3 = 3` (đúng)
- 0 đơn: `(0 + 3 - 1) // 3 = 2 // 3 = 0` (đúng)

## 2. start của trang 1 và công thức đúng

- Với trang 1 (`page = 1`, `size = 3`), mã hiện tại tính `start = page * size = 1 * 3 = 3`.
- Trong `newest_first`, đơn mới nhất (`DH8007`) nằm ở vị trí `0`, tiếp theo là `DH8006` (vị trí `1`), `DH8005` (vị trí `2`), `DH8004` (vị trí `3`). Do `start = 3` nên trang 1 bỏ qua 3 đơn mới nhất và bắt đầu lấy từ `DH8004`.
- Vì `page` đánh số từ 1, trang 1 ứng với 0 đơn đã đi qua ở các trang trước. Công thức đúng phải là:

```text
start = (page - 1) * size
```

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

- Mã cũ không kiểm tra tính hợp lệ của `page`, đồng thời dùng `start = page * size`. Khi `page = 0`, `start = 0 * 3 = 0`, nên `newest_first[0:3]` vẫn cắt và trả về 3 đơn mới nhất (`['DH8007', 'DH8006', 'DH8005']`).
- Trước khi lấy đơn, cần kiểm tra: `size > 0`, `page >= 1` và `page <= total_pages(len(orders), size)`. Nếu không thỏa (bao gồm trường hợp `orders` rỗng) thì trả về `[]`.

## 4. Bộ nhớ phụ của orders[::-1]

- Với khách có 50.000 đơn, lát cắt `orders[::-1]` tạo một list mới chứa toàn bộ 50.000 phần tử đảo ngược rồi mới cắt lấy 3 phần tử.
- Bộ nhớ phụ của `get_page` hiện tại là `O(n)` (phụ thuộc vào tổng số đơn `n`).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

- Danh sách `orders` dài `n = len(orders)` xếp từ cũ đến mới nên đơn mới nhất ở vị trí `n - 1`.
- Trang `page` cần bỏ qua `(page - 1) * size` đơn mới hơn ở các trang trước, nên đơn mới nhất của trang `page` nằm ở vị trí:

```text
i = n - 1 - (page - 1) * size
```

- Từ chỉ số `i`, lặp lùi về `i - 1, i - 2, ...` tối đa `size` lượt (dừng nếu `i < 0`) và thêm `orders[i]` vào danh sách kết quả.
- Chạy tay với trang 2 (`n = 7`, `page = 2`, `size = 3`), ta có `i = 7 - 1 - (2 - 1) * 3 = 3`:

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

Kết quả trả về cho trang 2 là `['DH8004', 'DH8003', 'DH8002']`.

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |

Giải thích: trước khi sửa, `orders[::-1]` phải duyệt và sao chép toàn bộ `n` đơn nên cả thời gian và bộ nhớ phụ đều là `O(n)`. Sau khi sửa, hàm chỉ đi lùi tối đa `size` chỉ số trên `orders` và tạo list kết quả dài tối đa `size` phần tử nên thời gian và bộ nhớ phụ đều chỉ còn `O(size)` (hoặc chính xác hơn là `O(min(size, n))`), không phụ thuộc vào `n`.
