## DẠNG 1: DẠNG ĐẦY ĐỦ

```sql
-- ① DẠNG ĐẦY ĐỦ - mỗi nhánh một điều kiện riêng (dùng nhiều nhất)
SELECT 
    <cột>,
    CASE
        WHEN <điều kiện hẹp nhất> THEN <nhãn> 
        -- xếp từ HẸP/CAO
        WHEN <điều kiện rộng hơn> THEN <nhãn> 
        -- xuống RỘNG/THẤP
        ELSE <nhãn mặc định> 
        -- luôn có, kể cả khi nghĩ là thừa
    END AS <tên cột> -- nhớ đặt tên
FROM <bảng>;
```

```sql
SELECT
    sv.ho_ten,
    d.diem,
    CASE
        WHEN d.diem >= 9 THEN 'Giỏi'
        WHEN d.diem >= 7 THEN 'Khá'
        WHEN d.diem >= 5 THEN 'Trung bình'
        WHEN d.diem >= 0 THEN 'Yếu'
        ELSE NULL
    END AS xep_loai
FROM sinh_vien sv;
LEFT JOIN diem d ON d.ma_sv = sv.ma_sv; -- JOIN đặt sau FROM


-- LƯU Ý: 

-- Xếp điều điểm từ lớn đến nhỏ vì:

-- WHEN d.diem >= 7 THEN 'Khá'
-- WHEN d.diem >= 9 THEN 'Giỏi'

-- Nếu điểm là 9 >= 7 suy ra 'Khá'
```





## DẠNG 2: DẠNG RÚT GỌN

```sql
-- ② DẠNG RÚT GỌN - khi chỉ so BẰNG với cùng một cột
SELECT 
    CASE <cột>
        WHEN <giá trị 1> THEN <nhãn>
        WHEN <giá trị 2> THEN <nhãn>
        ELSE <nhãn mặc định>
    END AS <tên cột>
FROM <bảng>;
-- ⚠ dạng này CHỈ so được dấu =. Cần >, <, BETWEEN, IS NULL thì phải dùng ①
```

```sql
-- Đoạn query chỉ để tham khảo 

SELECT 
    sv.ho_ten,
    CASE gioi_tinh
        WHEN 1 THEN 'Nam'
        WHEN 0 THEN 'Nữ'
        ELSE 'Không xác định'
    END
FROM sinh_vien sv;
```




# DẠNG 3: TRONG ORDER BY

```sql
-- ③ TRONG ORDER BY - tự định nghĩa thứ tự sắp xếp
SELECT ... FROM <bảng>
ORDER BY 
    CASE <cột>
        WHEN 'Xuất sắc' THEN 1
        WHEN 'Giỏi' THEN 2
        ELSE 3
    END;
-- trả về SỐ để sắp, chứ sắp theo chuỗi là ra thứ tự bảng chữ cái
```

Bạn có danh sách sinh viên và xếp loại (Xuất sắc, Giỏi, Khá,...) của từng sinh viên 

Bạn muốn xếp sinh viên theo thứ tự

1. Xuất sắc
2. Giỏi
3. Khá
4. Trung bình
5. Yếu

Nhưng nếu ``ORDER BY`` cột ``xep_loai`` thoe text thì nhận được thứ tự 

1. Giỏi
2. Khá
3. Trung bình
4. Xuất sắc

Nên cần gán thứ tự trước cho từng text xếp loại


```sql
-- Câu query chỉ để tham khảo

SELECT 
    sv.ho_ten,
    sv.xep_loai
FROM sinh_vien sv
ORDER BY
    CASE xep_loai
        WHEN 'Xuất sắc' THEN 1
        WHEN 'Giỏi' THEN 2
        WHEN 'Khá' THEN 3
        WHEN 'Trung bình' THEN 4
        ELSE 5
    END;
```



## DẠNG 4: TRONG HÀM TỔNG HỢP

```sql
-- ④ TRONG HÀM TỔNG HỢP - đếm/cộng CÓ ĐIỀU KIỆN
SELECT 
    <cột nhóm>,
    COUNT(*) AS tong,
    COUNT(CASE WHEN <điều kiện> THEN 1 END) AS thoa_dieu_kien,
    SUM( CASE WHEN <điều kiện> THEN 1 ELSE 0 END) AS cach_viet_khac
FROM <bảng> 
GROUP BY <cột nhóm>;
-- ⚠ với COUNT thì KHÔNG thêm ELSE 0 - xem bảng tra bên dưới
```

Giả sử có bảng

| ma_lhp | ma_sv | diem |
| ------ | ----- | ---- |
| LHP01 | SV01 | 9 |
| LHP01	| SV02 | 7 |
| LHP01	| SV03 | 4 | 
| LHP02	| SV04 | 8 |
| LHP02	| SV05 | 5 |


**Yêu cầu:**

- Đếm tổng số sinh viên của từng lớp học phần

- Số sinh viên có điểm trên 8 của từng lớp học phần 


```sql
SELECT
    COUNT(*) AS tong_so_sinh_vien,

    -- Cách 1:
    -- Đếm số sinh viên giỏi băng COUNT
    COUNT(
        CASE 
            WHEN sv.diem >= 8 THEN 1
        END 
    ) AS tong_so_sinh_vien_gioi


    -- Cách 2:
    -- Đếm số sinh viên bằng SUM 
    SUM(
        CASE 
            WHEN sv.diem >= 8 THEN 1
            ELSE 0
        END
    ) AS tong_so_sinh_vien_gioi_2

FROM sinh_vien sv
GROUP BY sv.ma_lhp;
```


## COALESCE và NULLIF


> 1. ``COALESCE:`` trả về giá trị đầu tiên không NULL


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

Ví dụ 3: Thay NULL bằng giá trị mặc định

```sql
SELECT COALESCE(email, 'Chưa cập nhật');
-- Nếu chưa có email thì hiển thị 'Chưa cập nhật'
```

> 2. ``NULLIF:`` trả về NULL nếu 2 giá trị bằng nhau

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


## COALESCE và NULLIF kết hợp

```sql
SELECT COALESCE(NULLIF(email, ''), 'Chưa cập nhật');
```

| email | NULLIF | COALESCE |
| --- | --- | --- |
| an@gmail.com | an@gmail.com | an@gmail.com |
| ' ' | ' ' == ' ' → NULL | Chưa cập nhật |
| NULL | NULL <> ' ' → NULL | Chưa cập nhật | 

