# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy (`Lỗi: ...`) |
| --- | --- | --- | --- |
| **1. Xem lịch theo tiêu chí** | - Chọn `"1"` (`str`)<br>- Tiêu chí `"1"`, `"2"` hoặc `"3"` (`str`, có `strip()`) | In danh sách 6 suất (hoặc toàn bộ suất) đã xếp theo tiêu chí, không sửa lịch gốc:<br>`STT. MÃ \| HH:MM \| P<phòng> \| <phim> \| <ghế> ghế` | Tiêu chí khác `"1"`, `"2"`, `"3"` (ví dụ `"0"`, `"4"`, `""`, `"giờ"`):<br>`Lỗi: Tiêu chí phải là 1, 2 hoặc 3` |
| **2. Đặt vé** | - Chọn `"2"` (`str`)<br>- Mã suất (`str`, không phân biệt hoa/thường)<br>- Số vé (`str` số nguyên dương) | Trừ số ghế trống của suất tương ứng và in:<br>`Đã đặt vé suất <MÃ>, còn <n> ghế` | - Không tìm thấy mã: `Lỗi: Không có suất <MÃ>`<br>- Suất có 0 ghế: `Lỗi: Suất <MÃ> đã hết vé`<br>- Số vé không phải số nguyên từ `1` đến `ghế trống`: `Lỗi: Số vé phải từ 1 đến <ghế trống>` |
| **3. Xem suất còn vé** | Chọn `"3"` (`str`) | In các suất có `ghế trống > 0`, xếp theo tiêu chí `1` (giờ tăng, cùng giờ phòng tăng) | Không có (các suất 0 ghế tự động bị lọc bỏ) |
| **4. Thoát** | Chọn `"4"` (`str`) | In `Tạm biệt!` và kết thúc chương trình | Không có |
| **Khác (1–4)** | Chuỗi bất kỳ khác `"1"`..`"4"` (`str`) | — | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

---

## 2. Luồng chương trình

Chương trình trong `main.py` khởi tạo lịch gốc bằng `make_shows()`, sau đó lặp `while True`:
1. Gọi `show_menu()` và đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
2. Trong khối `try ... except ValueError as error`:
   - `choice == "1"`: In menu phụ 3 tiêu chí, đọc `criterion`, gọi `sort_shows(shows, criterion)` và in kết quả bằng `show_rows()`.
   - `choice == "2"`: Nhập `code` và `seats_text`, gọi `book(shows, code, seats_text)` và in `Đã đặt vé suất <mã>, còn <n> ghế`.
   - `choice == "3"`: Gọi `still_open(shows)` và in bằng `show_rows()`.
   - `choice == "4"`: In `Tạm biệt!` và `break`.
   - Nhánh `else`: In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.
3. Nếu phát sinh `ValueError`, in `Lỗi: <error>` và tiếp tục vòng lặp menu.

```mermaid
flowchart TD
    Start(["Bắt đầu: shows = make_shows()"]) --> Menu["show_menu() & nhập choice"]
    Menu --> C1{"choice == '1'?"}
    C1 -- Đúng --> A1["In 3 tiêu chí -> nhập criterion -> sort_shows() -> show_rows()"] --> Err
    C1 -- Sai --> C2{"choice == '2'?"}
    C2 -- Đúng --> A2["Nhập code, seats_text -> book() -> in kết quả"] --> Err
    C2 -- Sai --> C3{"choice == '3'?"}
    C3 -- Đúng --> A3["still_open() -> show_rows()"] --> Menu
    C3 -- Sai --> C4{"choice == '4'?"}
    C4 -- Đúng --> End(["In 'Tạm biệt!' & Kết thúc"])
    C4 -- Sai --> Inv["In 'Lựa chọn không hợp lệ...'"] --> Menu
    Err{"Có ValueError?"} -- Có --> PrintErr["In 'Lỗi: ...'"] --> Menu
    Err -- Không --> Menu
```

---

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Mỗi phần tử suất chiếu có dạng `[mã (0), phim (1), giờ (2), phòng (3), ghế trống (4)]`.

### Khóa tuple của từng tiêu chí
- **Tiêu chí `"1"` (giờ tăng, cùng giờ phòng tăng):** `key=lambda s: (s[2], s[3])`
- **Tiêu chí `"2"` (ghế trống giảm, cùng ghế giờ tăng, rồi phòng tăng):** `key=lambda s: (-s[4], s[2], s[3])`
- **Tiêu chí `"3"` (tên phim A-Z, cùng phim giờ tăng):** `key=lambda s: (s[1], s[2])`

### Cách Python so sánh hai tuple
Python so sánh hai tuple theo **thứ tự từ điển (lexicographical order)** từ phần tử đầu tiên (chỉ số `0`) trở đi:
- So sánh cặp phần tử ở vị trí `0`: nếu khác nhau thì quyết định ngay kết quả lớn/nhỏ.
- Nếu bằng nhau, tiếp tục so sánh vị trí `1`, rồi vị trí `2`, ... cho đến khi gặp cặp khác nhau đầu tiên.
- Với tiêu chí `"2"`, phần tử đầu là `-s[4]` (đổi dấu số ghế trống): số ghế càng lớn thì `-s[4]` càng nhỏ nên đứng trước; khi `-s[4]` bằng nhau, Python tự động so tiếp `s[2]` (giờ tăng dần) và `s[3]` (phòng tăng dần).

### Chạy tay tiêu chí 2 trên 6 suất mẫu
Dữ liệu gốc `make_shows()`:
- `S01`: `["S01", "Lật Mặt 8", "19:30", 3, 42]` → khóa `(-42, "19:30", 3)`
- `S02`: `["S02", "Doraemon", "09:15", 1, 120]` → khóa `(-120, "09:15", 1)`
- `S03`: `["S03", "Lật Mặt 8", "09:15", 2, 42]` → khóa `(-42, "09:15", 2)`
- `S04`: `["S04", "Mai", "21:50", 1, 0]` → khóa `(0, "21:50", 1)`
- `S05`: `["S05", "Doraemon", "14:00", 2, 80]` → khóa `(-80, "14:00", 2)`
- `S06`: `["S06", "Mai", "19:30", 1, 42]` → khóa `(-42, "19:30", 1)`

Sắp xếp các khóa tuple tăng dần:
1. `(-120, "09:15", 1)` → **`S02`**
2. `(-80, "14:00", 2)` → **`S05`**
3. `(-42, "09:15", 2)` → **`S03`**
4. `(-42, "19:30", 1)` → **`S06`**
5. `(-42, "19:30", 3)` → **`S01`**
6. `(0, "21:50", 1)` → **`S04`**

Thứ tự kết quả: `S02, S05, S03, S06, S01, S04`.

---

## 4. Vì sao `reverse=True` sai

Nếu dùng khóa `(s[4], s[2], s[3])` kèm `reverse=True`, Python sẽ đảo ngược **toàn bộ** phép so sánh trên cả 3 thành phần của tuple (ghế giảm, **giờ giảm**, **phòng giảm**), thay vì chỉ giảm ở số ghế trống.

Ở nhóm có cùng `42` ghế (`S01`, `S03`, `S06`):
- Với `reverse=True`, thứ tự khóa giảm dần sẽ là:
  `(42, "19:30", 3)` > `(42, "19:30", 1)` > `(42, "09:15", 2)`
- Kết quả sai cụ thể: **`S01` (19:30, P3) → `S06` (19:30, P1) → `S03` (09:15, P2)** (giờ muộn đứng trước giờ sớm, phòng lớn đứng trước phòng nhỏ).
- Trong khi kết quả đúng phải là: **`S03` (09:15, P2) → `S06` (19:30, P1) → `S01` (19:30, P3)**.

---

## 5. Big-O, `sorted` và `list.sort()`

- **Độ phức tạp của `sort_shows`:**
  - Thời gian: $O(n \log n)$ với $n$ là số suất chiếu (Python dùng Timsort cho `sorted()`). Với $n = 20.000$, $n \log_2 n \approx 2.9 \times 10^5$ phép so sánh, chạy rất nhanh (dưới 2 giây).
  - Không gian: $O(n)$ để tạo danh sách mới và bộ nhớ tạm của Timsort.
- **Khác biệt giữa `sorted()` và `list.sort()`:**
  - `sorted(shows, key=...)` **trả về một list mới** đã sắp xếp và **giữ nguyên** danh sách `shows` ban đầu — phù hợp với yêu cầu không làm mất thứ tự lên lịch gốc (Bẫy 3).
  - `list.sort()` sắp xếp **trực tiếp tại chỗ (in-place)** lên chính danh sách đang gọi và **trả về `None`**, nên vừa làm hỏng lịch gốc vừa dễ gây lỗi nếu gán kết quả trả về.
