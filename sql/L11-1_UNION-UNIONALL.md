## UNION và UNION ALL giải quyết vấn đề gì

Ta có: 

- ``JOIN`` nối theo chiều ngang

- ``UNION/UNION ALL`` nối theo chiều dọc


**Yêu cầu**

Tạo danh sách sinh vien từ 2 bảng ``sinh_vien`` và  ``cuu_sinh_vien``

```sql
SELECT ma_sv, ho_ten, lop FROM sinh_vien

UNION

SELECT ma_sv, ho_ten, lop FROM cuu_sinh_vien;
```

```sql
SELECT ma_sv, ho_ten, lop FROM sinh_vien

UNION ALL

SELECT ma_sv, ho_ten, lop FROM cuu_sinh_vien;
```


## Khác nhau giữa UNION và UNION ALL

- ``UNION`` ghép dọc không trùng nhau - chậm hơn

    - 2 row xem là trùng nhau khi tất cả các cột được chọn đều giống nhau

        - SV001-Nam-CNTT001 == SV001-Nam-CNTT001

        - SV001-Nam-CNTT001 != SV001-Nam-CNTT1  

- ``UNION ALL`` ghép dọc toàn bộ có thể trùng nhau - nhanh hơn


## LỖI PHỔ BIẾN UNION và UNION ALL

### 1. UNION và NULL
```sql
SELECT ma_sv, ho_ten, email FROM sinh_vien

UNION
-- UNION ALL

SELECT ma_sv, ho_ten, email FROM cuu_sinh_vien;
```

Do bảng ``cuu_sinh_vien`` là những thông tin rất cũ chưa có cột ``email``



### 2. SELECT sai số lượng cột

```sql
SELECT ma_sv, ho_ten, lop FROM sinh_vien

UNION
-- UNION ALL

SELECT ma_sv FROM cuu_sinh_vien;


-- ERROR: each UNION query must have the same number of columns.
```


### 3. Kiểu dữ liệu của các cột tương ứng không tương thích


```sql
SELECT ho_ten FROM sinh_vien

UNION
-- UNION ALL

SELECT diem FROM cuu_sinh_vien;
```

Ví dụ:
- ho_ten là VARCHAR nhưng 
- diem là INTEGER,
 
PostgreSQL có thể báo lỗi không thể xác định kiểu dữ liệu chung.


### 4. Thứ tự cột không tương ứng với nhau

```sql
SELECT ho_ten, diem FROM sinh_vien

UNION
-- UNION ALL

SELECT diem, ho_ten FROM cuu_sinh_vien;
```

Thứ tự đúng là ``ho_ten`` sau đó đến ``diem``


### 5. ORDER BY chỉ được đặt ở cuối UNION

```sql
SELECT ma_sv
FROM lop_a
ORDER BY ma_sv -- SAI

UNION

SELECT ma_sv
FROM lop_b;
```

```sql
SELECT ma_sv
FROM lop_a

UNION

SELECT ma_sv
FROM lop_b;

ORDER BY ma_sv -- ĐÚNG

-- ORDER BY sau khi đã UNION
```


### 6. ORDER BY cột không tồn tại

```sql
SELECT ma_sv
FROM lop_a

UNION

SELECT ma_sv
FROM lop_b;

ORDER BY diem
```

Cột ``diem`` không tồn tại nên cần chọn cột khác 



