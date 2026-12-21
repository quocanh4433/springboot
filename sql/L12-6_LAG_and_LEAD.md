Bài **L12-5_ROW BETWEEN** ROW PRECEDING và FOLLOWING chọn phạm vị để tính toán

Nếu không cần tính toán chỉ cần biết thông tin của hàng trước hoặc sau hàng hiện tại

Tiếp tục với bảng giao dịch

| ma_gd | loai_gd | so_tien | 
| ------ | ------ | ------- | 
| GD001 | ăn uống   | 300 | 
| GD002 | mua sắm   | 400 | 
| GD003 | sức khỏe  | 100 |
| GD004 | du lịch   | NULL |
| GD005 | quà cáp   | 600 |

## LAG - Lấy dữ liều dòng phía trước

```sql
SELECT 
    ma_gd,
    loai_gd,
    so_tien,
    LAG(so_tien, 1) OVER(
        ORDER BY ma_gd
    ) AS so_tien_truoc
FROM table_gd;

-- Mỗi giao dich lấy sô tiền trước đó
```

Kết quả:

| ma_gd | loai_gd | so_tien | so_tien_truoc |
| ------ | ------ | ------- | ------------- |
| GD001 | ăn uống   | 300   | NULL          | 
| GD002 | mua sắm   | 400   | 300           |
| GD003 | sức khỏe  | 100   | 400           |
| GD004 | du lịch   | NULL  | 100           |
| GD005 | quà cáp   | 600   | NULL          |

```sql
SELECT 
    ma_gd,
    loai_gd,
    so_tien,
    LAG(so_tien, 2) OVER(
        ORDER BY ma_gd
    ) AS so_tien_truoc
FROM table_gd;

-- Mỗi giao dich lấy sô tiền trước đó 2 dòng
```

Kết quả:

| ma_gd | loai_gd | so_tien | so_tien_truoc |
| ------ | ------ | ------- | ------------- |
| GD001 | ăn uống   | 300   | NULL          | 
| GD002 | mua sắm   | 400   | NULL          |
| GD003 | sức khỏe  | 100   | 300           |
| GD004 | du lịch   | NULL  | 400           |
| GD005 | quà cáp   | 600   | 100           |

## LEAD - Lấy dữ liều dòng phía sau

```sql
SELECT 
    ma_gd,
    loai_gd,
    so_tien,
    LEAD(so_tien, 1) OVER(
        ORDER BY ma_gd
    ) AS so_tien_sau
FROM table_gd;

-- Mỗi giao dich lấy sô tiền sau đó
-- Thay 1 = 2 nếu muốn lấy 2 dòng sau đó
```

Kết quả:

| ma_gd | loai_gd | so_tien | so_tien_sau   |
| ------ | ------ | ------- | ------------- |
| GD001 | ăn uống   | 300   | 400           | 
| GD002 | mua sắm   | 400   | 100           |
| GD003 | sức khỏe  | 100   | NULL          |
| GD004 | du lịch   | NULL  | 600           |
| GD005 | quà cáp   | 600   | NULL          |


## LAG và LEAD - Với tham số thứ 3

```sql
LAG(column, offset, default_value) OVER (...)
LEAD(column, offset, default_value) OVER (...)
```
- column: Cột cần lấy giá trị.
- offset: Số dòng muốn lùi về hoặc tiến tới.
- default_value: Giá trị thay thế nếu không tồn tại dòng tương ứng.

```sql
SELECT 
    ma_gd,
    loai_gd,
    so_tien,
    LAG(so_tien, 1, 0) OVER(
        ORDER BY ma_gd
    ) AS so_tien_truoc
FROM table_gd;
```

Kết quả:

| ma_gd | loai_gd | so_tien | so_tien_truoc |
| ------ | ------ | ------- | ------------- |
| GD001 | ăn uống   | 300   | 0             | 
| GD002 | mua sắm   | 400   | 300           |
| GD003 | sức khỏe  | 100   | 400           |
| GD004 | du lịch   | NULL  | 100           |
| GD005 | quà cáp   | 600   | 0             |

```sql
SELECT 
    ma_gd,
    loai_gd,
    so_tien,
    LEAD(so_tien, 1, 0) OVER(
        ORDER BY ma_gd
    ) AS so_tien_truoc
FROM 
```

Kết quả:

| ma_gd | loai_gd | so_tien | so_tien_sau   |
| ------ | ------ | ------- | ------------- |
| GD001 | ăn uống   | 300   | 400           | 
| GD002 | mua sắm   | 400   | 100           |
| GD003 | sức khỏe  | 100   | 0             |
| GD004 | du lịch   | NULL  | 600           |
| GD005 | quà cáp   | 600   | 0             |


``LƯU Ý:``

- Kiếu dữ liệu default trùng với kiểu dữ liệu cột

- ERROR: function lag(integer, integer, unknown) does not exist 

- HINT: No function matches the given name and argument types.