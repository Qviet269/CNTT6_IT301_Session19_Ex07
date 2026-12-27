# Phân tích lỗi: tra mọi đơn của một khách

## 1. Chạy tay insert_position(keys, "KH03"), mã hiện tại

`keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]` (`len = 7`), `target = "KH03"`.

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | `"KH03"` | 7 | `keys[3] == "KH03"` -> `return mid` (`3`) ngay lập tức |

- **Kết quả mã hiện tại:** `3`.
- **Kết quả đúng phải là:** `1` (chỉ số đầu tiên có `"KH03"`).

## 2. Lỗi làm thiếu đơn

- **Dòng gây lỗi:** Nhánh `if keys[mid] == target: return mid` trong `insert_position`.
- **Trái với bước nào của giải thuật:** Trái với **bước B3** (không có nhánh dừng khi bằng nhau; khi `keys[mid] >= target` phải ghi `ket_qua = mid` rồi tìm tiếp bên trái `hi = mid - 1`).
- **Vì sao tra `KH01` vẫn đúng:** `KH01` chỉ có **1 đơn duy nhất** (nằm tại chỉ số `0`), nên khi dừng sớm tại `keys[mid] == "KH01"`, `mid` chỉ có thể là `0` (cũng chính là vị trí đầu tiên).

## 3. Chạy tay orders_of(orders, "KH07"), mã hiện tại

`insert_position(keys, "KH07")` trả về `5`. Khởi tạo `i = 5`, `result = []`.

| Vòng `while` | `i` | `keys[i]` | Kết quả so sánh `keys[i] == "KH07"` | `result` |
|---|---|---|---|---|
| 1 | 5 | `"KH07"` | `True` | `["GH10160"]` |
| 2 | 6 | `"KH07"` | `True` | `["GH10160", "GH10194"]` |
| 3 | 7 | *(không tồn tại)* | **Lỗi `IndexError: list index out of range`** | — |

Lần đọc gây lỗi là ở vòng 3 khi `i = 7` (bằng `len(keys)`), cố truy cập `keys[7]`.

## 4. Lỗi IndexError và điều kiện while đúng

- **Vì sao chỉ xảy ra với khách có đơn ở cuối list:** Với khách ở giữa (`KH01`, `KH03`, `KH04`), khi tăng `i` ra khỏi nhóm đơn của khách (hoặc ngay ở vị trí chèn với `KH04`), `keys[i]` vẫn nằm trong list và mang mã khách lớn hơn (`"KH03"`, `"KH05"`), làm `keys[i] == customer` trả về `False` và dừng vòng lặp an toàn. Riêng `KH07` nằm ở cuối list nên khi đọc hết đơn cuối (`i = 6`), `i` tăng lên `7` (vượt ngoài biên list).
- **Điều kiện `while` đúng:**
  ```python
  while i < len(keys) and keys[i] == customer: