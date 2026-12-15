## COALESCE: Trả về giá trị đầu tiên không NULL

```sql
COALESCE(value1, value2, value3, ...)
```

Ví dụ 1: 

```sql
SELECT COALESCE(NULL, NULL, 10, 20);
-- 10
```

Ví dụ 2: 

```sql
SELECT COALESCE(NULL, 'Nguyễn Văn An', 'Trần Văn B');
-- Nguyễn Văn An
```

Ví dụ 3: Lắp thông tin ``NULL`` bằng giá trị mặc định

```sql
SELECT COALESCE(email, 'Chưa cập nhật');
-- Nếu chưa có email thì hiển thị 'Chưa cập nhật'
```

Ví dụ 4: ``COALESCE`` nhiều tầng

```sql
SELECT 
    ho_ten, 
    COALESCE(email, sdt, 'Không có thông tin liên hệ') AS lien_he
FROM sinh_vien
```

Ví dụ 5: ``BẪY``

```sql
-- Câu query tham khảo

SELECT 
    sv.ho_ten,
    COALESCE(sv.diem, 0);
FROM sinh_vien sv;
```

Nhìn query gọn nhưng

Môn chưa thi điểm là ``NULL`` chuyển thành ``0`` điểm

Nếu tiếp tục tính điểm trung bình bằng ``AVG()`` thì sai thông tin

Nên giữ nguyên điểm
```sql
SELECT 
    sv.ho_ten,
    sv.diem
FROM sinh_vien sv;
```


## NULLIF: Trả về NULL nếu 2 giá trị bằng nhau

```sql
NULLIF(value1, value2)
-- value1 == value2    →  NULL
-- value 1 != value2   →  value1
```

Ví dụ 1:

```sql
SELECT NULLIF(10, 20);
-- 10
```

Ví dụ 2:

```sql
SELECT NULLIF('', '');
-- NULL
```

Ví dụ 3:

```sql
SELECT NULLIF(email, '');
-- Nếu email == '' → NULL
-- Nếu có email → email
```

Trong ví dụ 3 lọc ra email hợp lệ nhưng khi người dùng nhập rỗng thì kết quả là ``NULL``

Lúc này cần kết hợp cả ``COALESCE`` và ``NULLIF``


## COALESCE - NULLIF kết hợp

```sql
SELECT COALESCE(NULLIF(email, ''), 'Chưa cập nhật');
```

| email | NULLIF | COALESCE |
| --- | --- | --- |
| an@gmail.com | an@gmail.com | an@gmail.com |
| ' ' | ' ' == ' ' → NULL | Chưa cập nhật |
| NULL | NULL <> ' ' → NULL | Chưa cập nhật | 


## Bẫy chia 0

Tính điểm trung bình của sinh viên

```sql
SELECT
    ma_sv,
    SUM(diem) / COUNT(diem)AS diem_tb
FROM diem
GROUP BY ma_sv;
```

Nếu sinh viên chưa có điểm thì ``COUNT(diem)`` bằng ``0`` lỗi `` ERROR: division by zero``

Nên sửa lại thanh

```sql
SELECT
    ma_sv,
    SUM(diem) / NULLIF(COUNT(diem), 0) AS diem_tb
FROM diem
GROUP BY ma_sv;
```