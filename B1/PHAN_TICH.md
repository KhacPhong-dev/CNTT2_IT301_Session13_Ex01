# Phân tích lỗi: danh bạ tài xế

## 1. Chạy tay kịch bản (mã hiện tại)

| Ký tự | h của TX1001 | h của TX1010 |
|---|---|---|
| `T` (84) | 84 | 84 |
| `X` (88) | 172 | 172 |
| `1` (49) | 221 | 221 |
| `0` (48) | 269 | 269 |
| `0` / `1` | 317 | 318 |
| `1` / `0` | 366 | 366 |

Hai mã đều cho `h = 366` (cùng vào ô `366 % 8 = 6`) vì mã hiện tại chỉ cộng dồn `ord(ch)`. Phép cộng có tính giao hoán nên hai mã có cùng các ký tự chỉ đổi chỗ cho nhau sẽ cho tổng `h` bằng nhau.

## 2. Khoảng giá trị của h và số ô tối đa được dùng

Với mã từ `TX00000` đến `TX99999`, phần `"TX"` có tổng `84 + 88 = 172`, 5 chữ số từ `'0'` (48) đến `'9'` (57) nên `h` nằm trong đoạn từ `172 + 5 * 48 = 412` đến `172 + 5 * 57 = 457`.
Đoạn `[412, 457]` chỉ có `457 - 412 + 1 = 46` giá trị nguyên, nên dù bảng có 32.768 ô thì cách cộng này cũng chỉ dùng được tối đa 46 ô (còn nếu chưa sửa cả dòng `% 8` thì chỉ dùng tối đa 8 ô).

## 3. Dòng làm các ô từ 8 trở đi luôn rỗng

Dòng `return h % 8` chia dư cố định cho 8 nên chỉ số trả về chỉ từ 0 đến 7, làm các ô từ 8 trở đi luôn rỗng. Sửa thành `return h % self._capacity` để chỉ số luôn nằm trong `0` đến `self._capacity - 1`.

## 4. Chạy tay hàm băm đúng (h % 16)

| Ký tự | `h % 16` của TX1001 | `h % 16` của TX1010 |
|---|---|---|
| `T` (84) | 4 | 4 |
| `X` (88) | 4 | 4 |
| `1` (49) | 13 | 13 |
| `0` (48) | 3 | 3 |
| `0` / `1` | 13 | 14 |
| `1` / `0` | 4 | 2 |

`TX1001` rơi vào ô 4 còn `TX1010` rơi vào ô 2, hai mã không còn chung ô.

## 5. Ô dài nhất với 20.000 tài xế, trước và sau khi sửa

Chạy thử với 20.000 mã (`TX00000` đến `TX19999`) trên `DriverTable(32768)`:
- Mã hiện tại: chỉ dùng 8 ô, ô dài nhất có 2.506 cặp; một lần `get` mã có sẵn phải so sánh trung bình khoảng 1.250,5 cặp (mã không có phải duyệt hết khoảng 2.500 cặp).
- Sau khi sửa: dùng 7.982 ô, ô dài nhất còn 7 cặp; một lần `get` mã có sẵn so sánh trung bình khoảng 2,24 cặp (mã không có trung bình khoảng 0,61 cặp).

## 6. Tính đúng hay tốc độ

Cùng một mã thì `_index` luôn trả về cùng một ô, và bảng dùng chaining nên các cặp trùng ô được giữ chung trong danh sách của ô đó chứ không đè lên nhau; lúc `get`, hàm duyệt ô và so khớp `pair[0] == code` nên vẫn trả đúng tên. Lỗi hàm băm này không làm sai tính đúng mà ảnh hưởng tới tốc độ (tra cứu chậm như tìm trên `list`).

## 7. Tăng số ô mà quên sửa dòng return

Nếu tăng bảng từ 16 lên 32 ô mà dòng `return` vẫn chia dư cho số cố định cũ (`% 8`, hoặc sửa cứng `% 16`) thay vì `self._capacity`, chỉ số không bao giờ rơi vào `16..31`. Toàn bộ 16 ô mới luôn rỗng, tốn bộ nhớ mà dữ liệu vẫn dồn ở các ô cũ.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hai mã hoán vị trên bảng 16 ô: `put("TX1001", "An")`, `put("TX1010", "Bình")` | Khác ô (`4` và `2`), `get` trả `"An"`, `"Bình"` | Ô `4` và `2`, trả `"An"`, `"Bình"` |
| Mã có chỉ số > 8 trên bảng 16 ô: `_index("TX1009")` | `12` | `12` |
| Mã không có trong bảng: `get("TX9999", "không có")` | `"không có"` | `"không có"` |
| Cập nhật mã đã có: `put("TX1001", "An")` rồi `put("TX1001", "An (ca tối)")` | `get("TX1001")` trả `"An (ca tối)"`, `_size` bằng `1` | `"An (ca tối)"`, `_size = 1` |
