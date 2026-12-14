## CURRENT_DATE 

Chỉ hiển thị date

```sql
SELECT CURRENT_DATE;

-- Mon Dec 14 2026 00:00:00 GMT+0000 (Coordinated Universal Time)
```


## NOW()

Hiển thị date + timestamp + timezone

```sql
SELECT NOW();

-- Mon Dec 14 2026 04:39:35 GMT+0000 (Coordinated Universal Time)
```

> Vẫn chưa hiểu lí do cả 2 hiển thị như nhau ???


## EXTRACT(): Trích xuất

```sql
SELECT EXTRACT(YEAR FROM DATE '2025-12-24');
SELECT EXTRACT(YEAR FROM '2025-12-24'::DATE);
-- 2025


SELECT EXTRACT(MONTH FROM DATE '2025-12-24');
SELECT EXTRACT(MONTH FROM '2025-12-24'::DATE);
-- 12



-- LƯU Ý:

-- Khai báo DATE trước ngày tháng đẻ SQL nhận biết kiểu dữ liệu 

-- ::DATE là ép kiểu

-- Cả 2 đều được
```



## AGE(): Khoảng cách giữa 2 mốc

```sql
SELECT AGE(DATE '2025-12-31', DATE '2024-12-24')::TEXT;
-- 1 year 7 days


-- LƯU Ý 
-- AGE(ngày_sau, ngày_trước)


SELECT AGE(DATE '2024-12-31', DATE '2025-12-24')::TEXT;
-- -1 year -7 days
```


## <cột ngày> + INTERVAL '7 days' -- cộng/trừ thời gian


```sql
-- Cộng 1 tháng
SELECT CURRENT_DATE + INTERVAL '1 month';

-- Cộng 1 năm
SELECT CURRENT_DATE + INTERVAL '1 year';

-- Trừ 7 ngày
SELECT CURRENT_DATE - INTERVAL '7 days';

-- Cộng 2 giờ
SELECT NOW() + INTERVAL '2 hours';

```