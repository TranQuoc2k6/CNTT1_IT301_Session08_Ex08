Danh sách mẫu: `ZM001 <-> ZM002 <-> ZM003`, `head` = ZM001, `tail` = ZM003.
 
## 1. Phân tích lỗi
 
**1. Vị trí của `current` và hướng dời của `prev_song` (mã cũ).**
Sau `play_first()`, `current` ở node **ZM001** (`current = head`). Sau `next_song()`, `current` ở node **ZM002**. Lệnh `prev_song()` của mã cũ là `self.current = self.current.next`, tức đi theo liên kết **`next`**, nên từ ZM002 nó sang **ZM003** (bài sau) chứ không lùi về ZM001. Đây là lý do dòng thứ ba của Console in `Đang phát: ZM003`.
 
**2. Dòng cần sửa.** Trong `prev_song`, đổi `self.current = self.current.next` thành `self.current = self.current.prev`.
 
**3. Lần "Bài trước" thứ hai của mã cũ.** `current` đang ở ZM003, mà `ZM003.next` là `None` (đây là node cuối). Lệnh gán biến `current` thành **`None`**. Dòng `return "Đang phát: " + self.current.value` sau đó truy cập `.value` của `None`, và `None` không có thuộc tính nào tên `value`, nên Python báo `AttributeError: 'NoneType' object has no attribute 'value'` (đã chạy thật, lỗi ở dòng 41 của bản cũ).
 
**4. Sau lỗi đó, trình phát còn biết bài đang phát không?** **Không.** `current` là tham chiếu duy nhất nhớ "bài đang phát" và nó đã bị ghi đè bằng `None`. `head`, `tail` vẫn còn nhưng không cho biết bài nào đang phát. Vì vậy phải **kiểm tra biên trước khi dời `current`**: lệnh gán là không thể hoàn tác, sau khi gán thì không còn cách nào lấy lại node cũ (nếu không lưu trước vào biến khác). Kiểm tra trước thì khi không dời được, `current` giữ nguyên.
 
**5. Điều kiện nhận biết biên chỉ bằng `current`** (với `current` khác `None`):
- Đang ở **bài cuối**: `self.current.next is None`.
- Đang ở **bài đầu**: `self.current.prev is None`.
 
**6. Trình phát mới mở.** `current` là `None` (và `head`, `tail` cũng là `None`). `next_song()` của mã cũ báo `AttributeError: 'NoneType' object has no attribute 'next'` ở dòng `self.current = self.current.next`, tức **ngay dòng đầu tiên** của thân hàm, trước khi tới `return`.
 
**7. `play_first()` khi danh sách chưa có bài nào.** Mã cũ gán `current = head = None`, rồi `self.current.value` báo `AttributeError: 'NoneType' object has no attribute 'value'`. Cần kiểm tra `self.head is None` trước: nếu đúng thì trả `Danh sách phát đang trống.` và để `current` nguyên là `None`.
 
**8. Độ phức tạp.**
- Danh sách liên kết đôi: mỗi lần bấm nút chỉ đọc một con trỏ (`next` hoặc `prev`), so sánh với `None` và gán một lần, tốn **O(1)** (vài bước cố định) dù danh sách có 3 hay 3.000 bài.
- Danh sách liên kết **đơn** (chỉ có `next`): "Bài trước" phải biết node đứng trước `current`, mà node không giữ con trỏ lùi. Muốn tìm phải duyệt từ `head` đến khi gặp node có `next` là `current`, tốn tối đa n - 1 bước, tức **O(n)**; với 3.000 bài và đang ở bài cuối là gần 3.000 bước. "Bài tiếp theo" vẫn O(1).
 
## 2. Cách sửa
 
| Phương thức | Thứ tự kiểm tra | Hành động khi qua hết kiểm tra |
|---|---|---|
| `play_first` | `head is None` → `Danh sách phát đang trống.` | `current = head` |
| `next_song` | 1. `current is None` → `Chưa phát bài nào.` 2. `current.next is None` → `Đã ở bài cuối, không thể chuyển tiếp.` | `current = current.next` |
| `prev_song` | 1. `current is None` → `Chưa phát bài nào.` 2. `current.prev is None` → `Đã ở bài đầu, không thể lùi.` | `current = current.prev` |
 
**Thứ tự kiểm tra quan trọng:** phải kiểm tra `current is None` **trước** `current.next is None`. Nếu đảo ngược, khi `current` là `None` thì chính biểu thức `current.next` đã báo `AttributeError`.
 
## 3. Chạy tay kịch bản của nhóm
 
| Lần bấm | Trước | Điều kiện biên | Sau (`current`) | Trả về |
|---|---|---|---|---|
| `play_first` | None | `head` khác None | ZM001 | `Đang phát: ZM001` |
| `next_song` | ZM001 | `next` khác None | ZM002 | `Đang phát: ZM002` |
| `prev_song` | ZM002 | `prev` khác None | ZM001 | `Đang phát: ZM001` |
| `prev_song` | ZM001 | `prev` là None | ZM001 (giữ) | `Đã ở bài đầu, không thể lùi.` |
| `next_song` | ZM001 | `next` khác None | ZM002 | `Đang phát: ZM002` |
| `next_song` | ZM002 | `next` khác None | ZM003 | `Đang phát: ZM003` |
| `next_song` | ZM003 | `next` là None | ZM003 (giữ) | `Đã ở bài cuối, không thể chuyển tiếp.` |
| `next_song` | ZM003 | `next` là None | ZM003 (giữ) | `Đã ở bài cuối, không thể chuyển tiếp.` |
 
Trình phát mới mở: `next_song()` → `current` là None → `Chưa phát bài nào.`; `play_first()` → `head` là None → `Danh sách phát đang trống.`
 
Kết quả chạy `python trinh_phat.py` khớp từng dòng với kịch bản của đề; `pytest -q` đạt 5/5 test.
