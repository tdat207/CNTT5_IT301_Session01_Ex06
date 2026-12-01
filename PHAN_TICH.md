# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên

batch / 2 ra kiểu float.
Biểu thức chia đôi làm tròn lên bằng số nguyên: (batch + 1) // 2.
Thử với 625 đơn: (625 + 1) // 2 = 313.

## 2. Chạy tay 1.000 đơn, sức chứa 500

| Lượt | batch trước | Điều kiện batch >= capacity | batch sau |
|---|---|---|---|
| 1 | 1000 | Đúng | 500.0 |
| 2 | 500.0 | Đúng | 250.0 |
| 3 | 250.0 | Sai | dừng |

Bị chia thêm 1 lần vì khi batch = 500 đã đủ sức chứa nhưng dấu >= vẫn đúng.

Cách sửa điều kiện: đổi batch >= capacity thành batch > capacity.

## 3. Vì sao capacity = 0 làm vòng lặp không dừng

| Lượt | batch |
|---|---|
| 1 | 50.0 |
| 2 | 25.0 |
| 3 | 12.5 |
| 4 | 6.25 |

Vì batch chia đôi mãi vẫn không âm (>= 0) nên điều kiện vòng lặp luôn đúng.

Kiểm tra cần thêm trước vòng lặp: nếu capacity <= 0 thì return None.

## 4. Số lần chia đôi theo n

| n | Số lần chia |
|---|---|
| 1.000 | 1 |
| 10.000 | 5 |
| 100.000 | 8 |
| 1.000.000 | 11 |

n tăng 10 lần thì số lần chia tăng thêm 3 đến 4 lần.

## 5. Vì sao là O(log n)

Mỗi lượt chia đôi làm số đơn giảm một nửa nên số lượt lặp là log n. Không ghi cơ số vì đổi cơ số chỉ nhân thêm hằng số, Big-O bỏ qua hằng số.

## 6. Ước lượng với 8.000.000 đơn

8.000.000 gấp 8 lần 1.000.000 (2^3 = 8) nên chia thêm 3 lần: 11 + 3 = 14 lần. Chạy code ra (14, 489).
