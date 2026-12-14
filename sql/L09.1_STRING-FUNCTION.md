## || : Nối chuỗi

```sql
SELECT sv.ma_sv || '_' || sv.ho_ten AS thong_tin_sv
FROM sinh_vien sv
LIMIT 1;

-- thong_tin_sv
-- SV001_NAME

-- Nếu ma_Sv hoặc ho_ten NULL 
-- Kết quả trả về NULL
```


## CONCAT()

Khác với ``||`` nếu gặp ``NULL`` thì bỏ qua và nối phần còn lại

```sql
SELECT CONCAT('AAA', NULL, 'BBB')

-- Kết quả: AAABBB
```


## SUBSTRING

Ký tự đầu tiên bắt đầu từ 1

> DẠNG 1: SUBSTRING(<cột>, <từ>, <mấy ký tự>) 
```sql
SELECT SUBSTRING('AVA', 2, 1)

-- Bắt đầu từ 2 và lấy 1 ký tự
-- Kết quả: 'V'
```


> DẠNG 2: SUBSTRING(<cột> FROM <từ>) -- bỏ tham số 3 = lấy tới hết chuỗi
```sql
SELECT SUBSTRING('AVA' FROM 2)

-- Bắt đầu từ 2 và lấy hết
-- Kết quả: 'VA'
```


## REPLACE

```sql
REPLACE(<cột>, <tìm>, <thay bằng>) -- thay mọi chỗ khớp
```

```sql
SELECT REPLACE('banana', 'a', 'o');
-- bonono
```


## UPPER and LOWER

```sql
SELECT UPPER(sv.ho_ten) AS "Họ & Tên"
FROM sinh_vien sv
LIMIT 3;

-- Tương tự cho LOWER()
```

## LENGTH

```sql
SELECT sv.ho_ten, LENGTH(sv.ho_ten) AS so_ki_tu
FROM sinh_vien sv;
```

## TRIM 

```sql
SELECT TRIM(sv.ho_ten)
FROM sinh_vien sv;
```


