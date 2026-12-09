# Phân tích Bài 3 – Dọn danh sách đơn thuốc online (Pharmacity)
 
## 1. Input/Output
 
| Hàm / chức năng | Input | Output trường hợp thường | Bẫy |
|---|---|---|---|
| `compact(orders)` | `list` các đơn `[mã, trạng thái, tiền]` | `(số đơn MOI, số lần gán)`; đơn MOI dồn lên đầu giữ thứ tự, đơn HUY về cuối | Bẫy 3: `[]` → `(0, 0)`. Bẫy 1: thứ tự các đơn MOI không đổi |
| `drop_cancelled(orders)` | như trên | số đơn đã bỏ; list chỉ còn đơn MOI | không có đơn hủy → `0`, list giữ nguyên. Bẫy 4: 200.000 đơn chạy xong trong khoảng 0,01 giây |
| `merge_duplicates(orders)` | như trên | số đơn đã bỏ; mỗi nhóm trùng liền nhau còn đơn đầu | Bẫy 2: `A, B, A` → `0`, list giữ nguyên. Bẫy 3: `[]` → `0` |
| `reverse_in_place(orders)` | như trên | không trả gì (`None`); list đảo ngược | Bẫy 3: `[]` hoặc một đơn: giữ nguyên, không báo lỗi |
| `add_order(orders, code, amount_text)` | `str`, `str` | trả đơn mới `["PC1007", "MOI", 75000]` (mã được viết hoa, bỏ khoảng trắng) và thêm vào cuối | Bẫy 5: `PC12` → `Mã đơn phải có dạng PC và 4 chữ số`; `0`, `-5`, `1o0`, rỗng → `Số tiền phải là số nguyên dương` (kiểm tra mã trước, tiền sau) |
| `cancel_order(orders, code)` | `str` | số đơn đã hủy (hủy hết mọi đơn MOI cùng mã) | Bẫy 5: mã không có hoặc đã hủy hết → `Không có đơn <MÃ> đang chờ` |
| Chức năng 1 – Xem | không | `<i>. <mã> \| <trạng thái> \| <tiền>` từng đơn, rồi `Tổng: <n> đơn` | list rỗng → `Chưa có đơn nào.` |
| Chức năng 4 – Dọn | `1/2/3` | `Đã bỏ <k> đơn hủy. Còn <n> đơn.` / `Đã gộp <k> đơn trùng. Còn <n> đơn.` / `Đã đảo thứ tự danh sách.` | Bẫy 5: menu phụ sai → `Lựa chọn không hợp lệ.` |
| Menu chính | `1`–`5` | chạy chức năng tương ứng | Bẫy 5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |
 
**Luồng chương trình (mã giả):**
 
```
orders = make_orders()
lặp mãi:
    in menu chính; đọc lựa chọn
    1 → in từng đơn + tổng (hoặc "Chưa có đơn nào.")
    2 → hỏi mã, hỏi tiền; add_order; lỗi → in "Lỗi: ..."
    3 → hỏi mã; cancel_order; in "Đã hủy <k> đơn." hoặc "Lỗi: ..."
    4 → menu phụ: 1 drop_cancelled | 2 merge_duplicates | 3 reverse_in_place | khác → "Lựa chọn không hợp lệ."
    5 → in lời chào, thoát vòng lặp
    khác → in thông báo menu sai
```
 
## 2. Ý tưởng hai chỉ số (đọc / ghi)
 
`compact` duyệt một lượt từ trái sang phải với hai chỉ số:
 
- `read_index`: đơn đang xét.
- `write_index`: chỗ sẽ đặt đơn MOI kế tiếp.
 
**Bất biến** (luôn đúng trước mỗi bước): mọi vị trí trước `write_index` là đơn MOI đã dồn xong, giữ đúng thứ tự; các vị trí từ `write_index` đến `read_index - 1` toàn là đơn HUY. Vì vậy khi gặp đơn MOI ở `read_index`, vị trí `write_index` chắc chắn đang chứa một đơn HUY, và hoán đổi hai ô này vừa đưa đơn MOI về đúng chỗ, vừa đẩy đơn HUY ra phía sau. Nếu `read_index == write_index` thì đơn đã ở đúng chỗ, không cần gán gì.
 
Quy ước đếm: mỗi lần hoán đổi tính **2 lần gán** (`orders[write_index] = ...` và `orders[read_index] = ...`).
 
## 3. Chạy tay `compact` trên 9 đơn mẫu
 
Viết tắt: số là mã đơn (`1001` = PC1001), chữ `H` là đơn HUY.
 
Danh sách ban đầu: `1001 1002H 1003 1003 1004H 1005 1005 1005 1006`
 
| `read_index` | Đơn đọc | `write_index` trước | Hành động | `write_index` sau | List sau bước | Số lần gán (cộng dồn) |
|---|---|---|---|---|---|---|
| 0 | 1001 MOI | 0 | cùng chỗ, không gán | 1 | `1001 1002H 1003 1003 1004H 1005 1005 1005 1006` | 0 |
| 1 | 1002 HUY | 1 | bỏ qua | 1 | không đổi | 0 |
| 2 | 1003 MOI | 1 | hoán đổi ô 1 và 2 | 2 | `1001 1003 1002H 1003 1004H 1005 1005 1005 1006` | 2 |
| 3 | 1003 MOI | 2 | hoán đổi ô 2 và 3 | 3 | `1001 1003 1003 1002H 1004H 1005 1005 1005 1006` | 4 |
| 4 | 1004 HUY | 3 | bỏ qua | 3 | không đổi | 4 |
| 5 | 1005 MOI | 3 | hoán đổi ô 3 và 5 | 4 | `1001 1003 1003 1005 1004H 1002H 1005 1005 1006` | 6 |
| 6 | 1005 MOI | 4 | hoán đổi ô 4 và 6 | 5 | `1001 1003 1003 1005 1005 1002H 1004H 1005 1006` | 8 |
| 7 | 1005 MOI | 5 | hoán đổi ô 5 và 7 | 6 | `1001 1003 1003 1005 1005 1005 1004H 1002H 1006` | 10 |
| 8 | 1006 MOI | 6 | hoán đổi ô 6 và 8 | 7 | `1001 1003 1003 1005 1005 1005 1006 1002H 1004H` | 12 |
 
Kết quả: `compact` trả `(7, 12)`. Bảy đơn MOI đứng đầu theo đúng thứ tự cũ, hai đơn HUY ở cuối. `drop_cancelled` sau đó cắt đuôi từ vị trí 7, bỏ được `9 - 7 = 2` đơn.
 
## 4. So sánh `remove` trong vòng lặp và dồn tại chỗ
 
| | Bỏ bằng `remove`/`pop` trong vòng lặp | Dồn tại chỗ (`compact` + cắt đuôi) |
|---|---|---|
| Mỗi lần bỏ một đơn | dịch **toàn bộ phần đứng sau** sang trái | không dịch gì |
| 9 đơn mẫu, 2 đơn hủy | bỏ PC1002 dịch 7 phần tử, bỏ PC1004 dịch 4 phần tử, tổng **11** | **12** lần gán (6 lần hoán đổi), mỗi đơn chỉ được xét 1 lần |
| n đơn, m đơn hủy | tối đa khoảng n × m phần tử bị dịch, tức **O(n·m)**, xấu nhất **O(n²)** khi m cỡ n/2 | **O(n)** thời gian, O(1) bộ nhớ thêm |
 
Với 9 đơn thì hai cách ngang nhau, khác biệt chỉ lộ ra khi danh sách lớn. Đo thật (đơn hủy xen kẽ, một đơn hủy cứ một đơn mới):
 
| Số đơn | Vòng lặp `pop` | `drop_cancelled` |
|---|---|---|
| 20.000 | 0,015 giây | 0,001 giây |
| 40.000 | 0,060 giây | 0,002 giây |
| 80.000 | 0,240 giây | 0,006 giây |
| 200.000 | (suy ra khoảng 1,5 giây) | 0,014 giây |
 
Nhân đôi số đơn thì thời gian vòng lặp `pop` tăng gấp 4 (đúng dạng bình phương), còn dồn tại chỗ tăng gấp 2 (tuyến tính). Dòng "suy ra" là ước lượng theo quy luật đó, không phải số đo.
 
**Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được?** Cắt đuôi chỉ giải phóng các phần tử từ vị trí `k` trở đi; phía sau chúng không còn phần tử nào nên **không phải dịch ai**. Chi phí tỉ lệ với số phần tử bị cắt (tối đa n) và chỉ trả một lần, nên tổng vẫn O(n). Ngược lại, mỗi lần gọi `remove`/`pop` ở giữa list phải dịch cả phần đuôi, và bị gọi m lần.
 
## 5. Các hàm còn lại
 
- `merge_duplicates`: cũng hai chỉ số. Đơn đầu luôn được giữ (`write_index` bắt đầu ở 1); với mỗi `read_index`, so mã đơn với mã của đơn được giữ gần nhất (`orders[write_index - 1]`); khác thì ghi vào `write_index` và tăng chỉ số; cuối cùng cắt đuôi một lần. O(n).
- `reverse_in_place`: `left_index = 0`, `right_index = len - 1`; trong khi `left_index < right_index` thì hoán đổi hai ô rồi thu hẹp vào giữa. Rỗng hoặc một đơn thì điều kiện sai ngay, không chạy lần nào. O(n), thực hiện khoảng n/2 lần hoán đổi.
 