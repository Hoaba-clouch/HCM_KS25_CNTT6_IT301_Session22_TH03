# Phân tích và thiết kế: khung giờ đông chuyến của Be

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem số chuyến từng giờ | Không có | Từng dòng `<h>h: <số> chuyến` (`0..23`), cuối cùng `Có <n> giờ` | Không có |
| 2. Khung giờ đông nhất | Số giờ của khung `k` (`str` -> `int` từ `1..n`) | `Đông nhất: <s>h-<e>h, <tổng> chuyến` (chọn khung sớm nhất nếu bằng nhau) | `k <= 0`, `k > n`, chữ, rỗng -> `Lỗi: Số giờ phải là số nguyên từ 1 đến <n>` |
| 3. Khung giờ vắng nhất | Số giờ của khung `k` (`str` -> `int` từ `1..n`) | `Vắng nhất: <s>h-<e>h, <tổng> chuyến` (chọn khung sớm nhất nếu bằng nhau) | Tương tự chức năng 2 |
| 4. Trung bình trượt | Số giờ của khung `k` (`str` -> `int` từ `1..n`) | `Trung bình trượt <k> giờ (<m> khung): <v1> <v2> ...` (1 chữ số thập phân) | Tương tự chức năng 2 |
| 5. Thoát | Chọn `"5"` | `Tạm biệt!` và thoát vòng lặp | Chọn ngoài `1..5` -> `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

- Khởi tạo `trips = make_trips()` (24 giờ, không bị thay đổi trong suốt phiên chạy).
- Lặp `while True`: gọi `show_menu()`, đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
- Rẽ nhánh theo `choice`:
  - `"1"`: in lần lượt từng giờ `0h..23h` và dòng `Có {len(trips)} giờ`.
  - `"2"`, `"3"`, `"4"`: bọc `try...except ValueError`, gọi `check_window(..., len(trips))` để kiểm tra `k`, sau đó gọi `busiest`, `quietest` hoặc `moving_average` và in kết quả đúng mẫu.
  - `"5"`: in `Tạm biệt!` và `break`.
  - Khác: in thông báo lựa chọn không hợp lệ.
- Lỗi `ValueError as e` luôn in `Lỗi: {e}` và quay lại menu chính.

## 3. Các bước, lưu đồ của `window_sums`; chạy tay `k = 3`

**Các bước thuật toán `window_sums(trips, k)`:**
- **B1:** Nếu `k <= 0` hoặc `k > len(trips)`, trả về `[]`.
- **B2:** Tính tổng khung đầu tiên `current_sum = sum(trips[:k])`, khởi tạo `sums = [current_sum]`.
- **B3:** Với `i` chạy từ `k` đến `len(trips) - 1`:
  - Cập nhật `current_sum = current_sum + trips[i] - trips[i - k]` (thêm giờ mới vào bên phải, bỏ giờ cũ nhất bên trái).
  - Thêm `current_sum` vào `sums`.
- **B4:** Trả về `sums`.

```text
[B1: k <= 0 or k > n?] --(Đúng)--> [Trả về []]
         | (Sai)
         v
[B2: current_sum = sum(trips[:k]), sums = [current_sum], i = k]
         |
         v
[B3: i < n ?] --(Sai)--> [B4: Trả về sums]
     | (Đúng)
     v
[current_sum += trips[i] - trips[i - k]; sums.append(current_sum); i += 1] --> quay lại B3
```

**Chạy tay 5 khung đầu với `k = 3` trên dữ liệu mẫu** (`[40, 25, 15, 10, 20, 60, 180, ...]`):

| Khung | Giờ thêm vào | Giờ bỏ ra | Tổng |
|---|---|---|---|
| `0h-2h` | `0h (40), 1h (25), 2h (15)` (khởi tạo) | — | `40 + 25 + 15 = 80` |
| `1h-3h` | `3h (10)` | `0h (40)` | `80 + 10 - 40 = 50` |
| `2h-4h` | `4h (20)` | `1h (25)` | `50 + 20 - 25 = 45` |
| `3h-5h` | `5h (60)` | `2h (15)` | `45 + 60 - 15 = 90` |
| `4h-6h` | `6h (180)` | `3h (10)` | `90 + 180 - 10 = 260` |

## 4. Số khung; dấu so sánh trong `busiest`

- **Số khung:** Với $n$ giờ và độ dài khung $k$ ($1 \le k \le n$), giờ bắt đầu $s$ chạy từ $0$ đến $n - k$, nên có tất cả **$n - k + 1$** khung. Khi $k > n$, không đủ $k$ giờ liên tiếp để tạo dù chỉ một khung nên kết quả là `[]` / `None`.
- **Dấu so sánh trong `busiest`:** Phải dùng **`>`** (`if sums[i] > best_total:`), **không dùng `>=`**. Nếu dùng `>=`, khi gặp khung sau có tổng bằng khung trước đang giữ kỷ lục, biến `best_start` sẽ bị ghi đè sang khung muộn hơn. Ví dụ với `k = 1`, giờ `8` có `510` chuyến và giờ `18` cũng có `510` chuyến: dùng `>` giữ nguyên `best_start = 8` (`8h-8h`), còn dùng `>=` sẽ trả sai thành `18h-18h`. (Tương tự `quietest` dùng `<` để giữ khung sớm nhất).

## 5. Số phép cộng và Big-O

Với $n = 300.000$ giờ và khung $k = 100.000$ giờ (có $m = n - k + 1 = 200.001$ khung):
- **Bản cũ (cộng lại từng khung):** mỗi khung tốn $k - 1 = 99.999$ phép cộng -> tổng cộng $200.001 \times 99.999 \approx 2 \times 10^{10}$ phép cộng. Độ phức tạp thời gian $O((n - k + 1) \cdot k)$, xấu nhất $O(n^2)$ khi $k \approx n / 2$; bộ nhớ phụ $O(n - k + 1)$.
- **Bản mới (cửa sổ trượt):** tính khung đầu tốn $k - 1 = 99.999$ phép cộng, $200.000$ khung sau mỗi khung chỉ tốn **1 phép cộng + 1 phép trừ** ($400.000$ phép tính), tổng cộng khoảng $500.000$ phép tính (nhanh hơn khoảng 40.000 lần). Độ phức tạp thời gian $O(n)$, bộ nhớ phụ $O(n - k + 1)$ để lưu kết quả `sums` (hoặc $O(1)$ nếu chỉ tìm `busiest`/`quietest` không lưu mảng).
