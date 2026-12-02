# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | - Cách xem: `str` (`"1"`, `"2"`)<br>- Nếu chọn `2`: số giao dịch `k` (`str` chuyển thành `int` dương) | - Cách `1`: in toàn bộ giao dịch kèm `số dư <tiền>` sau mỗi dòng (tính trong 1 lượt duyệt)<br>- Cách `2`: in `k` giao dịch gần nhất theo thứ tự mới nhất trước (`k > n` thì in tất cả) | - `k` không phải số nguyên dương (`0`, `-1`, `abc`, `""`): `Lỗi: Số giao dịch phải là số nguyên dương`<br>- Cách xem khác `1, 2`: `Lựa chọn không hợp lệ.` |
| 2 | - Loại giao dịch: `str` (`"THU"` hoặc `"CHI"`, không phân biệt hoa/thường)<br>- Số tiền: `str` chuyển thành `int` dương | Tự sinh mã `GD<stt>` (ít nhất 3 chữ số), thêm vào cuối sổ và in `Đã ghi <mã>. Số dư: <tiền>` (chi đúng bằng số dư hợp lệ, số dư về `0đ`) | - Loại khác `THU`/`CHI`: `Lỗi: Loại giao dịch phải là THU hoặc CHI`<br>- Số tiền `<= 0`, số thực, hoặc chữ: `Lỗi: Số tiền phải là số nguyên dương`<br>- Chi vượt số dư: `Lỗi: Không đủ tiền trong quỹ: số dư <tiền>`<br>*(Sổ giữ nguyên khi có lỗi)* |
| 3 (2 báo cáo) | - Cách báo cáo: `str` (`"1"`, `"2"`) | - Cách `1`: `Tổng thu: <thu> \| Tổng chi: <chi> \| Số dư: <dư>`<br>- Cách `2`: in top 3 khoản chi lớn nhất (`1. <mã> \| CHI \| <tiền>`), bằng nhau giữ thứ tự trong sổ, không làm đổi sổ | - Chưa có khoản chi nào (cách `2`): `Chưa có khoản chi nào.`<br>- Cách báo cáo khác `1, 2`: `Lựa chọn không hợp lệ.` |
| 4 | Không cần nhập thêm | Bảng đo thời gian `balance` (ms, kèm hệ số tăng) và `sys.getsizeof` của list sổ (byte) với `n = 20000, 40000, 80000` | Tự tạo sổ giả lập độc lập, không làm ảnh hưởng sổ quỹ ca hiện tại |
| Menu chính, menu phụ | Lựa chọn: `str` | - Menu chính `1..4`: chạy chức năng tương ứng rồi quay lại menu<br>- Menu chính `5`: in `Chốt ca với số dư <tiền>. Tạm biệt!` và thoát | - Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

```text
1. Khởi tạo book = make_book() (bản sao 6 giao dịch mẫu GD001..GD006, quỹ đầu ca OPENING = 2.000.000đ).
2. Lặp vô hạn:
   a. Gọi show_menu() in menu chính (1..5).
   b. Đọc lựa chọn choice.
   c. Nếu choice == "1": gọi view_menu(book):
        - Chọn 1: gọi running_balances(book) tính số dư từng dòng trong một lượt O(n), in từng dòng.
        - Chọn 2: đọc k, kiểm tra nguyên dương (sai in lỗi), duyệt ngược tối đa k phần tử cuối để in.
        - Khác: in "Lựa chọn không hợp lệ."
   d. Nếu choice == "2": gọi add_menu(book):
        - Đọc loại giao dịch và số tiền; gọi add_tx(book, kind, amount) trong khối try/except ValueError.
        - Hợp lệ: in "Đã ghi <mã>. Số dư: <tiền>".
        - Lỗi: in "Lỗi: <thông báo>", sổ giữ nguyên.
   e. Nếu choice == "3": gọi report_menu(book):
        - Chọn 1: gọi totals(book), in tổng thu, tổng chi, số dư.
        - Chọn 2: gọi top_expenses(book, 3); nếu rỗng in "Chưa có khoản chi nào.", ngược lại in danh sách đánh số.
        - Khác: in "Lựa chọn không hợp lệ."
   f. Nếu choice == "4": gọi benchmark_menu() đo với n = 20.000, 40.000, 80.000 và in bảng kết quả.
   g. Nếu choice == "5": in "Chốt ca với số dư <tiền>. Tạm biệt!" và thoát vòng lặp.
   h. Ngược lại: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| Cộng lại từ đầu cho mỗi dòng | $1 + 2 + \dots + n = \frac{n(n+1)}{2}$ | $O(n^2)$ | $\approx 8 \times 10^8$ phép cộng/trừ (~25–30 giây trên Python, dễ treo màn hình) |
| Một lượt duyệt | $n$ | $O(n)$ | $40.000$ phép cộng/trừ (~2–3 ms, nhanh hơn hàng chục nghìn lần) |

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: Python 3.14.5 (64-bit), Windows 11, Intel64.

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---|---|---|
| 20.000 | 0.67 | 173016 |
| 40.000 | 1.34 (x2.0) | 351064 |
| 80.000 | 2.95 (x2.2) | 711960 |

**Nhận xét:**
- **Khi `n` gấp đôi:**
  - Thời gian tính số dư tăng khoảng **2.0–2.2 lần**, khớp với độ phức tạp tuyến tính **O(n)** của hàm `balance`.
  - `sys.getsizeof` của list sổ tăng xấp xỉ **2.03 lần** (`351064 / 173016 ≈ 2.03`, `711960 / 351064 ≈ 2.03`), tăng tuyến tính **O(n)** theo số phần tử.
- **`sys.getsizeof` của list sổ có tính các list con không?**
  - **Không.** `sys.getsizeof(book)` chỉ đo kích thước bề mặt của chính đối tượng `list` ngoài cùng (phần header + mảng con trỏ 8 byte/phần tử trên hệ 64-bit cùng một phần vùng nhớ cấp phát dư khi list mở rộng), **không** cộng thêm bộ nhớ của các list con `[mã, loại, số tiền]` hay các đối tượng chuỗi và số nguyên bên trong chúng.
