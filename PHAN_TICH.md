# Phân tích lỗi: bảng Flash Sale

## 1. Chạy tay thêm 89

Ban đầu: `board = [49, 79, 99, 99, 149]`, sau `board.append(89)` được `[49, 79, 99, 99, 149, 89]`, `j = 4`.

| j | So sánh | Dịch? | board |
|---|---|---|---|
| 4 | `board[4] >= 89` (`149 >= 89`, Đúng) | Có (`board[5] = 149`) | `[49, 79, 99, 99, 149, 149]` |
| 3 | `board[3] >= 89` (`99 >= 89`, Đúng) | Có (`board[4] = 99`) | `[49, 79, 99, 99, 99, 149]` |
| 2 | `board[2] >= 89` (`99 >= 89`, Đúng) | Có (`board[3] = 99`) | `[49, 79, 99, 99, 99, 149]` |
| 1 | `board[1] >= 89` (`79 >= 89`, Sai) | Không (dừng vòng lặp) | `[49, 79, 99, 99, 99, 149]` |

- Sau vòng lặp: đặt `board[j + 1] = board[2] = 89` -> `board = [49, 79, 89, 99, 99, 149]`.
- Giá trị trả về của mã cũ: `return j` trả về `1` (lệch 1 ô so với vị trí thật là `2`).

## 2. Thêm 29

- Trước khi thêm `29`, bảng là `[49, 79, 89, 99, 99, 99, 149]`.
- Vòng dịch lần lượt dịch `149, 99, 99, 99, 89, 79` sang phải cho đến khi `j` giảm về `0`.
- Khi `j = 0`, điều kiện `while j > 0` bị **Sai** nên vòng lặp dừng ngay mà không xét `board[0]` (giá `49`).
- Do đó `49` không được dịch sang phải, và `board[j + 1] = board[1] = 29` bị kẹt ở vị trí `1` sau `49`.

## 3. Thêm 99 khi đã có hai món 99

- Trong mã cũ, món `99` mới bị đặt ở vị trí `3` (trước hai món `99` cũ), trả về vị trí `2`.
- Theo quy tắc đề bài (món mới đứng **sau** mọi món cùng giá đã có), món `99` mới phải được đặt ở vị trí `5` (sau cả hai món `99` cũ).
- Dòng gây khác biệt là điều kiện vòng lặp: `while j > 0 and board[j] >= price:` dùng dấu `>=` làm dịch cả các phần tử bằng `price`. Phải sửa thành `>`.

## 4. Lỗi vị trí trả về

- Dòng gây lỗi là `return j` (dòng cuối của hàm `insert_sorted`).
- Món mới được gán vào `board[j + 1]`, nên chỉ số thực tế của món mới là `j + 1`.
- Với bảng trống `empty = []`: sau `empty.append(59)` thì `len(empty) == 1`, nên `j = len(empty) - 2 = -1`. Vòng lặp không chạy, hàm gán `empty[0] = 59` rồi `return j` nên trả về `-1`.

## 5. Danh sách lỗi và dữ liệu làm lộ

Có tất cả **3 lỗi**:

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| Dùng `j > 0` thay vì `j >= 0` (bỏ sót ô 0) | `while j > 0 and board[j] >= price:` | `board = [49], price = 29` |
| Dùng `>=` thay vì `>` (dịch cả món cùng giá) | `while j > 0 and board[j] >= price:` | `board = [99], price = 99` |
| Trả về `j` thay vì `j + 1` (lệch -1 chỉ số) | `return j` | `board = [], price = 59` |

## 6. Số phép so sánh khi thêm một món

Với bảng có `n` phần tử (sau khi sửa):
- **Ít nhất:** `1` phép so sánh — xảy ra khi bảng có `n >= 1` phần tử và giá mới lớn hơn hoặc bằng phần tử cuối (`price >= board[n-1]`). (Nếu bảng rỗng `n = 0` thì tốn `0` phép so sánh).
- **Nhiều nhất:** `n` phép so sánh — xảy ra khi giá mới nhỏ hơn mọi phần tử trong bảng (phải đi từ `n - 1` về `0` và dịch toàn bộ `n` phần tử).

## 7. So với xếp lại cả bảng

- Chèn một lượt vào bảng đã xếp sẵn chỉ tốn từ $1$ đến $n$ phép so sánh ($O(n)$).
- Nếu thêm vào cuối rồi gọi lại Insertion sort cho cả bảng: dù bảng gần như đã xếp sẵn (mỗi phần tử đầu chỉ tốn 1 phép so sánh để đứng yên), thuật toán vẫn phải duyệt qua toàn bộ `n + 1` phần tử nên tốn ít nhất $2n$ phép so sánh (và nếu không cẩn thận còn dễ tốn $O(n^2)$). Chèn một lượt tiết kiệm đáng kể số lần duyệt và so sánh.

## 8. Bộ dữ liệu thử

| Dữ liệu | board và vị trí mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Bảng trống: `board = []`, `price = 59` | `[59]`, vị trí `0` | `[59]`, vị trí `0` |
| Giá rẻ nhất: `board = [49, 79]`, `price = 29` | `[29, 49, 79]`, vị trí `0` | `[29, 49, 79]`, vị trí `0` |
| Giá đắt nhất: `board = [49, 79]`, `price = 199` | `[49, 79, 199]`, vị trí `2` | `[49, 79, 199]`, vị trí `2` |
| Giá trùng: `board = [49, 99, 99, 149]`, `price = 99` | `[49, 99, 99, 99, 149]`, vị trí `3` | `[49, 99, 99, 99, 149]`, vị trí `3` |
| Giá ở giữa: `board = [49, 79, 99, 149]`, `price = 89` | `[49, 79, 89, 99, 149]`, vị trí `2` | `[49, 79, 89, 99, 149]`, vị trí `2` |