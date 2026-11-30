## COUNT

```sql
SELECT COUNT(ho_ten)
FROM sinh_vien

--- Kết quả: số sinh viên trong bảng
```


### COUNT(*) - COUNT(cột) - COUNT(DISTINCT ...)

| ID | lop |
| -- | ------|
| 1 | CNTT01 |
| 2 | NULL |
| 3 | CNTT02 |
| 4 | CNTT02 |
| 5 | NULL |


```sql
SELECT COUNT(*)
FROM sinh_vien;
--- KQ: 5


SELECT COUNT(lop)
FROM sinh_vien;
--- KQ: 3 (bỏ qua NULL)


SELECT COUNT(DISTINCT lop)
FROM sinh_vien;
--- KQ: 2 (CNTT01 và CNTT02 - bỏ qua NULL)
```





## AVG

> AVG: bỏ qua giá trị NULL

```sql
SELECT AVG(diem_tb)
FROM sinh_vien;

--- Kết quả: điểm trung bình tất cả sinh viên
```




## SUM

> SUM: bỏ qua giá trị NULL

```sql
SELECT SUM(hoc_phi)
FROM sinh_vien;

--- Kết quả: tổng số học phí của tất cả sinh viên
```





## MIN - MAX 

> MIN - MAX: bỏ qua giá trị NULL

``MIN`` và ``MAX`` có thể so sanh với bất kỳ giá trị nào: ngày tháng, số, chuỗi. Với ngày thì ``MIN`` ngày sớm nhất

| ID | ngay_nhap_hoc |
| -- | ------|
| 1 | 2021-12-31 |
| 2 | 2024-12-31 |


```sql
SELECT MIN(ngay_nhap_hoc) AS "Ngày nhập học sớm nhất"
FROM sinh_vien;

--- Kết quả: 2021-12-31
```


```sql
SELECT MAX(ngay_nhap_hoc) AS "Ngày nhập học muộn nhất nhất"
FROM sinh_vien;

--- Kết quả: 2024-12-31
```





## Kết hợp nhiều hàm 

```sql
SELECT
    COUNT(*) AS "Số học sinh"
    ROUND(AVG(diem_tb)) AS "Điểm trung bình"
    MIN(diem_tb) AS "Điểm thấp nhất"
    MAX(diem_tb) AS "Điểm cao nhất"
FROM sinh_vien;
```

| Số học sinh | Điểm trung bình | Điểm thấp nhất | Điểm cao nhất |
| ---------- | ---------- | ---------- | ---------- |
|  5  |  8.6 | 4.0 | 9.0 |





## Kết hợp WHERE lọc trước gộp sau


```sql
SELECT COUNT(*) AS "Số học sinh giỏi"
FROM sinh_vien
WHERE diem_tb >= 8;
```

``WHERE`` chạy trước ``COUNT`` chạy sau nên chỉ đếm số học sinh giỏi


```sql
SELECT ROUND(AVG(diem_tb)) AS "Điểm trung bình lớp CNTT01" 
FROM sinh_vien
WHERE lop == 'CNTT01';
```

``WHERE`` chạy trước ``AVG`` chạy sau nên chỉ tính điểm tb của lớp CNTT01






## BẪY 1: tất cả giá trị NULL

| ID | diem_tb |
| -- | ------|
| 1 | NULL |
| 2 | NULL |
| 3 | NULL |


```sql
SELECT AVG(diem_tb) 
FROM sinh_vien;

-- Kết quả: NULL
```


Để tránh kết quả là NULL

```sql
SELECT IFNULL(AVG(diem_tb), 0)
FROM sinh_vien;

--- Kết quả: 0
```

> Mọi hàm tổng hợp đều bỏ qua NULL trừ ``COUNT(*)``




## BẪY 2: NULL


| ID | hoc_phi |
| -- | ------|
| 1 | 130 |
| 2 | NULL |
| 3 | 140 |


ID=2 bị bỏ qua do hoc_phi == NULL. Lúc này học phí tb = (130 + 140)/2 = 135

```sql
--- SQL 1

SELECT AVG(hoc_phi)
FROM sinh_vien;

--- Kết quả: 135
```

Nếu cần chia cho tất cả sinh viên thì: 

```sql
--- SQL 2

SELECT AVG(hoc_phi) / COUNT(*) AS "Học phí TB của tất cá inh viên"
FROM sinh_vien;

--- Kết quả: 90
```

Hai câu SQL đều không sai nó chỉ trả lời cho 2 câu hỏi khác nhau


- TB học phí của sinh viên đã đóng học phí: ``SQL 1``

- TB học phí của tất cả sinh viên: ``SQL 2``





## BẪY 3: Trộn cột thường với hàm tổng hợp

```sql
SELECT ho_ten, MAX(diem_tb)
FROM sinh_vien
```

Câu truy vấn trên vô lý vì:

- ``SELECT ho_ten``: cho ra nhiều giá trị

- ``MAX(diem_tb)``: gộp bảng thành 1 giá trị


Chính xác hơn sẽ dùng ``GROUP BY`` sẽ học ở phần sau

Với kiến thức ở thời điểm này để lấy điểm cao nhất:


```sql
SELECT 
    ho_ten AS "Họ và tên"
    diem_tb AS "Điểm TB"
FROM sinh_vien
ORDER BY diem_tb DESC
LIMIT 1;
```