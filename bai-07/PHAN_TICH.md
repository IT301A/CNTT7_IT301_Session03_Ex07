# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay balance_after(10000000, 6, 3)

Với mã nguồn cũ, hàm tính lãi luôn dựa trên số tiền gốc ban đầu là 10.000.000đ, thay vì số dư của năm trước.

| Tầng (years) | Giá trị trả về | Lãi được tính trên |
|---|---:|---:|
| 1 | 10.600.000đ | 10.000.000đ |
| 2 | 11.200.000đ | 10.000.000đ |
| 3 | 11.800.000đ | 10.000.000đ |

**Vì sao năm 1 vẫn đúng:**

Năm đầu tiên, số dư đầu năm chính là số tiền gốc 10.000.000đ. Vì vậy, tính lãi trên tiền gốc vẫn cho kết quả chính xác là 10.600.000đ.

Tuy nhiên, từ năm thứ hai trở đi, chương trình vẫn tính lãi trên tiền gốc ban đầu nên không tính được lãi kép.

## 2. Phần ghép đúng

Cần lấy số dư của năm trước làm cơ sở tính lãi cho năm hiện tại.

Phần ghép đúng:

```python
previous_balance = balance_after(principal, rate, years - 1)
interest = previous_balance * rate // 100
return previous_balance + interest
```

Kiểm tra với 3 năm:

- Năm 1: 10.000.000 + 600.000 = 10.600.000đ.
- Năm 2: 10.600.000 + 636.000 = 11.236.000đ.
- Năm 3: 11.236.000 + 674.160 = 11.910.160đ.

Kết quả đúng là 11.910.160đ.

## 3. years = 0 và cơ sở đúng

Với mã nguồn hiện tại, khi gọi `balance_after(10000000, 6, 0)`, điều kiện `years == 1` không đúng.

Hàm tiếp tục gọi:

```python
balance_after(10000000, 6, -1)
```

Sau đó `years` tiếp tục giảm xuống -2, -3,... nên không bao giờ đạt điều kiện cơ sở. Cuối cùng chương trình gây lỗi `RecursionError`.

Cần sửa điều kiện cơ sở thành:

```python
if years == 0:
    return principal
```

Khi không gửi đủ một năm, người dùng nhận lại đúng số tiền gốc và không được hưởng lãi.

## 4. Chạy tay history(10000000, 6, 2)

Với mã nguồn cũ:

- Tầng `years = 0`: trả về `[10000000]`.
- Tầng `years = 1`: gọi `append()` để thêm số dư năm 1 vào danh sách. Tuy nhiên, `append()` trả về `None`, nên tầng này trả về `None`.
- Tầng `years = 2`: tiếp tục gọi `history(..., 1)`, nhận được `None`, sau đó thực hiện `None.append(...)`.

Vì vậy, tầng `years = 2` gây lỗi `AttributeError` vì `None` không có phương thức `append()`.

Nguyên nhân là `list.append(x)` chỉ thay đổi danh sách tại chỗ và không trả về danh sách.

## 5. history sau khi sửa; số lời gọi

Cần lưu danh sách nhận được từ lời gọi đệ quy vào một biến, sau đó sử dụng `append()` để thêm số dư năm hiện tại và cuối cùng trả về danh sách.

Cách sửa:

```python
balance_list = history(principal, rate, years - 1)
balance_list.append(balance_after(principal, rate, years))
return balance_list
```

Bản sửa này có gọi lại `balance_after()` ở mỗi tầng của `history`.

Với `years = n`:

- Hàm `history` được gọi n + 1 lần, tính cả tầng cơ sở.
- Hàm `balance_after` được gọi tổng cộng 1 + 2 + ... + n = n(n + 1)/2 lần.

Nếu tính cả hai hàm, tổng số lời gọi là:

`(n + 1) + n(n + 1)/2`

Có thể tối ưu bằng cách xây dựng lịch sử từ danh sách năm trước, lấy phần tử cuối cùng để tính số dư mới rồi thêm vào danh sách. Khi đó chỉ cần n + 1 lời gọi `history` và không cần gọi lại `balance_after` ở mỗi tầng.

## 6. Làm tròn từng năm và làm tròn ở cuối

Theo quy định ngân hàng, lãi phải được làm tròn xuống tới đồng ngay trong từng năm trước khi cộng vào số dư.

Nếu chỉ tính lãi kép một lần rồi làm tròn ở cuối, kết quả có thể khác với cách làm tròn từng năm vì phần lẻ của mỗi năm bị giữ lại để tiếp tục tính lãi.

Ví dụ:

| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
|---:|---:|---:|---:|---:|
| 101đ | 50% | 2 | 226đ | 227đ |

Giải thích:

**Làm tròn từng năm:**
- Năm 1: 101 + (101 × 50 // 100) = 151đ.
- Năm 2: 151 + (151 × 50 // 100) = 226đ.

**Làm tròn ở cuối:**
- Tính trực tiếp: 101 × 1,5 × 1,5 = 227,25đ.
- Làm tròn xuống: 227đ.

Hai kết quả khác nhau: 226đ và 227đ.

Vì vậy, cần sử dụng phép chia lấy phần nguyên `// 100` ở từng năm để đảm bảo kết quả chính xác theo quy định của ngân hàng.