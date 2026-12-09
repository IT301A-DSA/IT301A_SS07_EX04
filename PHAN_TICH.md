# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lộ trình | Không | `1. Kho Quận 1 -> 2. Chợ Bến Thành -> ...` (rỗng: `Lộ trình trống.`) | Không có |
| 2. Chèn điểm dừng | Vị trí (int), tên (str) | `Đã chèn vào vị trí <pos> (dịch <s> điểm).` | `Lỗi: Vị trí phải là số nguyên`; `Lỗi: Vị trí phải từ 1 đến <n+1>`; `Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự` |
| 3. Xóa điểm dừng | Vị trí (int) | `Đã xóa <tên> (dịch <s> điểm).` | `Lỗi: Vị trí phải là số nguyên`; `Lỗi: Vị trí phải từ 1 đến <n>` (cả khi lộ trình rỗng: `1 đến 0`) |
| 4. Sắp lại → 1. Đảo ngược | Lựa chọn con (str) | `Đã đảo ngược (<w> lần đổi chỗ).` | Lựa chọn con sai: `Lựa chọn không hợp lệ.` |
| 4. Sắp lại → 2. Xoay | Lựa chọn con (str), điểm bắt đầu k (int) | `Đã xoay (<w> lần đổi chỗ).` | `Lỗi: Vị trí phải là số nguyên`; `Lỗi: Vị trí phải từ 1 đến <n>` |
| 5. Thoát | Không | `Chúc tài xế giao hàng thuận lợi!` | Không có |
| Menu chính | Lựa chọn (str) | Chạy chức năng tương ứng | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. `main()` tạo lộ trình mẫu bằng `make_route()`.
2. Lặp: in menu, đọc lựa chọn (đã `strip()`).
3. Mỗi nhánh nằm trong `try`; mọi `ValueError` (vị trí không phải số, vị trí ngoài phạm vi, tên sai) được bắt và in `Lỗi: <thông báo>`, rồi quay lại menu.
4. Chèn: đọc vị trí bằng `read_pos`, đọc tên, gọi `insert_stop` (kiểm tra vị trí trước, rồi tên).
5. Xóa: đọc vị trí, gọi `remove_stop`.
6. Sắp lại: menu con, chọn 1 gọi `reverse_route`, chọn 2 đọc k rồi gọi `rotate_route`; lựa chọn khác in `Lựa chọn không hợp lệ.`
7. Chọn 5: in lời chào và `break`. Lựa chọn khác 1–5: in thông báo không hợp lệ.

## 3. Số điểm phải dịch

Lộ trình có n điểm.

| Thao tác | Vị trí 1 | Giữa | Cuối | Big-O |
|---|---|---|---|---|
| Chèn | n | n − pos + 1 (≈ n/2) | 0 (pos = n + 1) | O(n) |
| Xóa | n − 1 | n − pos (≈ n/2) | 0 (pos = n) | O(n) |

Ví dụ với lộ trình mẫu 5 điểm: chèn vào vị trí 2 dịch 4 điểm; xóa vị trí 3 dịch 2 điểm.

## 4. Xoay bằng ba lần đảo

Lộ trình mẫu, xoay để bắt đầu từ điểm 3 (k = 3): đoạn đầu là chỉ số 0..1, đoạn sau là 2..4.

| Bước | Lộ trình sau bước |
|---|---|
| Đảo đoạn đầu | Chợ Bến Thành, Kho Quận 1, Nhà thờ Đức Bà, Landmark 81, Thảo Điền |
| Đảo đoạn sau | Chợ Bến Thành, Kho Quận 1, Thảo Điền, Landmark 81, Nhà thờ Đức Bà |
| Đảo cả list | Nhà thờ Đức Bà, Landmark 81, Thảo Điền, Kho Quận 1, Chợ Bến Thành |

Số lần đổi chỗ, bộ nhớ phụ: ⌊(k−1)/2⌋ + ⌊(n−k+1)/2⌋ + ⌊n/2⌋ lần đổi chỗ, tức khoảng n lần, O(n) thời gian. Ví dụ trên: 1 + 1 + 2 = 4 lần. Bộ nhớ phụ O(1) (chỉ vài biến chỉ số), không tạo list mới.