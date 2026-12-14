## ROUND

> Không tham số - làm tròn thành số nguyên
```sql
ROUND(8.33) -- 8
```


> ROUND(<số>, <bao nhiêu số thập phân>)
```sql
ROUND(8.333, 2) -- 8.33
ROUND(8.666, 2) -- 8.37

-- Số thập phân kết tiếp từ 5 - 9: làm tròn lên
```


## CEIL & FLOOR

```sql
-- Số dương

CEIL(8.3) -- 9
FLOOR(8.3) -- 8
```

```sql
-- Số ấm

CEIL(-8.3) -- -8
FLOOR(-8.3) -- -9
```

## ABS 

```sql
SELECT ABS(100 - 120) AS chenhlech;
-- Kết quả: 20
```

## % và MOD PostgreSQL

```sql
SELECT 10 % 3;
-- Kết quả: 1
```

và

```sql
SELECT MOD(10, 3);
-- Kết quả: 1
```