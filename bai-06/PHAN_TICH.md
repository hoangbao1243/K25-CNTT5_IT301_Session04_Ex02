# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng

- Với list rỗng `[]`, `len(transactions)` bằng `0` nên không thỏa `len(transactions) == 1`; hàm chạy xuống dòng `transactions[0]` và gây lỗi `IndexError: list index out of range`.
- Cách sửa: kiểm tra `if not transactions: return None` trước nhánh `if len(transactions) == 1: return transactions[0]`.

## 2. Cây lời gọi

| List | Số lời gọi |
|---|---|
| [1, 2, 3] | 7 |
| [3, 2, 1] | 3 |

- Với `[1, 2, 3]` (tăng dần):
  - `largest([1, 2, 3])` gọi `largest([2, 3])` (lần 1 trong `if`), vì `1 > 3` sai nên gọi lại `largest([2, 3])` (lần 2 ở `return`).
  - Mỗi lần `largest([2, 3])` lại gọi `largest([3])` 2 lần (do `2 > 3` sai). Tổng cộng: `1 + 2 + 4 = 7` lời gọi.
- Với `[3, 2, 1]` (giảm dần):
  - `largest([3, 2, 1])` -> `largest([2, 1])` -> `largest([1])`. Ở mỗi tầng điều kiện `>` đều đúng nên không gọi nhánh thứ hai. Tổng cộng: `3` lời gọi.

## 3. Số lời gọi đo được với list tăng dần

| Độ dài | Số lời gọi |
|---|---|
| 10 | 1023 |
| 15 | 32767 |
| 20 | 1048575 |

Vì sao list giảm dần nhanh: khi giảm dần, phần tử đầu luôn lớn hơn phần còn lại nên nhánh `if` trả về ngay, mỗi tầng chỉ gọi đệ quy 1 lần (`n` lần). Còn khi tăng dần, điều kiện `if` luôn sai nên mỗi tầng gọi 2 lần trên phần còn lại, số lời gọi tăng theo hàm mũ `2^n - 1`.

## 4. Phần ghép mới; số lời gọi; Big-O

- Sửa phần ghép: lưu `rest_largest = largest(transactions[1:])` vào biến rồi mới so sánh với `transactions[0]`.
- Sau khi sửa, list dài `n` (`n >= 1`) chỉ cần đúng **n** lời gọi (list rỗng là 1 lời gọi).
- Big-O thời gian: **O(n)** theo số lời gọi đệ quy (nếu tính cả việc sao chép lát cắt `transactions[1:]` ở mỗi tầng thì là **O(n²)**).

## 5. Chi phí sao chép lát cắt

- Ở các lời gọi nối tiếp trên list dài `n`, lát cắt `transactions[1:]` có độ dài lần lượt là `n - 1`, `n - 2`, ..., `1`.
- Tổng số phần tử được sao chép: `(n - 1) + (n - 2) + ... + 1 = n(n - 1) / 2`.
- Khi `n` chỉ vài trăm (ví dụ `n = 500`), tổng số phần tử sao chép khoảng `124.750`, Python xử lý trong vài mili-giây nên không gây chậm đáng kể.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | `None` | `None` |
| `[75000]` | `75000` | `75000` |
| `[10000, 20000, 30000]` | `30000` | `30000` |
| `[500000, 1200000, 1200000, 300000]` | `1200000` | `1200000` |
