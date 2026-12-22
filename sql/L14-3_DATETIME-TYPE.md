## DATE / TIME TYPE

| Data Type | Mức độ | Kích thước |
| --------- | ------ | ---------- |
| DATE | 🟢 `Quan trọng`	| 32 bit = 4 byte | 
| TIMESTAMP | 🟢 `Quan trọng` |	64 bit = 8 byte |
| TIMESTAMPTZ |	🟢 `Quan trọng` |	64 bit = 8 byte |
| INTERVAL | 🔵 `Nên biết` |	128 bit = 16 byte |
| TIME | 🔵 `Nên biết` |	64 bit = 8 byte |


## Trường hợp thực tế

| Data Type | Trường hợp sử dụng | Tại sao chọn? |
| --------- | ------------------ | ------------- |
| DATE | Ngày sinh, ngày bắt đầu hợp đồng |	Chỉ cần ngày, không cần giờ |
| TIMESTAMP | Lịch hẹn nội bộ, thời điểm không gắn múi giờ | Lưu ngày giờ không kèm thông tin múi giờ |
| TIMESTAMPTZ |	Thời điểm thanh toán, đăng nhập, tạo đơn hàng |	Xử lý thời điểm nhất quán giữa nhiều múi giờ |
| INTERVAL | Thời hạn hợp đồng, khoảng thời gian | Biểu diễn khoảng thời gian |
| TIME | Giờ mở cửa, giờ bắt đầu ca làm | Chỉ cần thời gian trong ngày |

Ví dụ: 

```sql
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    order_date DATE,
    created_at TIMESTAMPTZ,
    delivery_time TIME,
    processing_time INTERVAL
);
```

> **Điều cần nhớ:** Database không cần lưu chuỗi "2026-12-22" hay "09:30:00" như bạn nhập. PostgreSQL lưu biểu diễn nhị phân và chuyển ngược lại thành định dạng dễ đọc khi bạn SELECT.

### 1. DATE - 4 Bytes (32 Bit)

Mốc thời gian PostgreSQL sử dụng  ``2000-01-01``

```sql
-- Giai đoạn 1: lưu xuống database
INSERT INTO orders (order_id, order_date)
VALUES (1, '2026-12-22');

-- Giai đoạn 2: hiển thị
SELECT order_id, order_date
FROM orders;
```

#### Giai đoạn 1: lưu xuống database

1. Tính số ngày từ PostgreSQL Epoch (2000-01-01).

```
2026-12-22 - 2000-01-01 = 9852 ngày
```

2. Biểu diễn nhị phân 32 bit

```
00000000 00000000 00100110 01101111
```

3. Lưu xuống database


#### Giai đoạn 2: hiển thị

1. Lấy mã nhị phân 

```
00000000 00000000 00100110 01101111
```


2. Chuyển sang thập phân

```
9852
```


2. Chuyển sang thập phân

```
Epoch + 9839 -> 2026-12-22
```

3. Chuyển sang text ``"2026-12-22"``


### 2. TIMESTAMP - 8 Bytes (64 Bit)

Mốc thời gian PostgreSQL sử dụng  ``2000-01-01 00:00:00``

```sql
INSERT INTO events (created_at)
VALUES ('2026-12-22 15:00:20');
```

1. Tính số ngày chênh lệch

```
2026-12-22 - 2000-01-01 = 9852 ngày
```

2. Tính microsecond

```

(9850 * 86400 + 15 * 3600 + 20 * 60) * 10^6 

= 851,342,420,000,000
```


3. Lưu vào db dưới dạng nhị phân

```
00000000 00000011
00000101 01001010
00011011 10010000
11100000 00000000
```

Hiển thị thi làm ngược lại


#### 3. TIMESTAMPTZ - 8 Bytes (64 Bit)

```sql
INSERT INTO orders (created_at)
VALUES ('2026-12-22 15:00:20+07');
```

1. Xác định UTC: ``+07``

2. Quy về giờ UTC chuẩn

``+07`` tức đi trước giờ chuẩn 7 tiếng nên cần trừ đi 7

```
15:00:20 - 7 tiếng = 08:00:20
```
Vậy thời gian chuẩn:

```
2026-12-22 08:00:20 UTC 
```

3. Tương tự như timestamp

    - tính ngày: ``2026-12-22 - 2000-01-01 = 9852``

    - tính giờ trong ngày ``08:00:20 = 8 × 3.600 + 20 = 28.820 giây``

    - chuyển sang microsecond ``(9.852 * 86.400 + 28.820) * 10^6 = 851241620000000``

4. chuyển sang binary 64bits

```
00000000 00000011 00000110 00110011
00100010 01100000 11001101 00000000
```