## 1. Số trang
`7 // 3 = 2`. Phép `//` làm tròn xuống, nên trang cuối chỉ có 1 đơn (DH8001) không được tính. Công thức làm tròn lên chỉ dùng số nguyên (với size > 0):
```python
(n_orders + size - 1) // size
```
## 2. Vì sao trang 1 thiếu đơn mới nhất
Với `page = 1`, `size = 3`, mã gốc tính `start = page * size = 3`.
Trong `newest_first`, đơn mới nhất (DH8007) ở **vị trí 0**. Bắt đầu từ vị trí 3 nghĩa là bỏ qua DH8007, DH8006, DH8005, nên trang 1 bắt đầu từ DH8004. Các trang sau cũng lệch đúng một trang, vì vậy trang 3 rỗng.
**Sửa:** số đơn đã đi qua trước trang `page` là `(page - 1) * size`, nên `start = (page - 1) * size`. Trang 1 cho `start = 0`.
DH8001 không xem được do hai lỗi: số trang bị làm tròn xuống (ứng dụng chỉ báo 2 trang) và `start` bị lệch (DH8001 bị đẩy lên trang 2).
## 3. Vì sao trang 0 hiện ra ba đơn
Với `page = 0`, mã gốc tính `start = 0 * 3 = 0`, nên `newest_first[0:3]` là ba đơn mới nhất. Mã không kiểm tra số trang có hợp lệ hay không. Số âm cũng có thể ra dữ liệu, vì Python hiểu chỉ số âm là đếm từ cuối list. Với `page = -2`, lát cắt là `newest_first[-6:-3]` và trả về `['DH8006', 'DH8005', 'DH8004']`.
**Điều kiện cần kiểm tra trước khi lấy đơn:**
- `page < 1`: trả về `[]`. Phải kiểm tra điều này cả sau khi sửa công thức thành `(page - 1) * size`.
- Trang vượt quá số trang: vị trí đơn mới nhất của trang nhỏ hơn 0, trả về `[]`. Nếu dùng chỉ số âm đó để đọc `orders`, Python có thể trả về đơn ở cuối list thay vì báo lỗi.
## 4. Bộ nhớ của `orders[::-1]`
Với khách có 50.000 đơn, `orders[::-1]` tạo một list mới có **50.000 phần tử**. Đây là các tham chiếu tới những chuỗi mã đơn đã có, bản thân các chuỗi không bị nhân đôi.
Bộ nhớ phụ của `get_page` hiện tại là **O(n)**. List này được tạo lại mỗi lần khách vuốt trang, dù mỗi trang chỉ cần tối đa size đơn. Bộ nhớ đó có thể được thu hồi sau khi hàm kết thúc, nhưng mỗi lần gọi vẫn phải cấp phát và sao chép n phần tử.
## 5. Viết lại `get_page`
`orders` xếp từ cũ đến mới, nên đơn mới nhất của cả danh sách ở vị trí `n - 1`. Trước trang `page` đã có `(page - 1) * size` đơn mới hơn. Vậy **đơn mới nhất của trang `page` ở vị trí**:
```
newest = n - 1 - (page - 1) * size
```

Từ `newest`, hàm đi lùi tối đa size vị trí:

```python
def get_page(orders, page, size):
    if page < 1:
        return []
    newest = len(orders) - 1 - (page - 1) * size
    if newest < 0:
        return []
    stop = max(newest - size, -1)
    return [orders[i] for i in range(newest, stop, -1)]
```

`range` không lấy giá trị `stop`. `max(..., -1)` giúp trang cuối dừng sau vị trí 0, không đi sang chỉ số âm. `range` không tạo list vị trí, nên list duy nhất được tạo là list kết quả.

**Chạy tay trang 2** (n = 7, size = 3):

- `page = 2` không nhỏ hơn 1.
- `newest = 7 - 1 - (2 - 1) * 3 = 3`, không nhỏ hơn 0.
- `stop = max(3 - 3, -1) = 0`.
- `range(3, 0, -1)` cho các vị trí 3, 2, 1.

**Trang cuối** (page = 3): `newest = 0`, `stop = max(-3, -1) = -1`, chỉ lấy vị trí 0, được `['DH8001']`.
