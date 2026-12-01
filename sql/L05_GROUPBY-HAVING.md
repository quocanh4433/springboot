## GROUP BY - Gom nhóm

| ID | lop |
| -- | ------|
| 1 | CNTT01 |
| 3 | CNTT02 |
| 4 | CNTT02 |

```sql
SELECT lop
FROM sinh_vien
GROUP BY lop;
```

Kết quả:

| lop |
| --- |
| CNTT01 |
| CNTT02 |
| CNTT02 |



## GROUP BY: nhiều cột

| ID | lop | gioi_tinh
| -- | ------| ----- |
| 1 | CNTT01 | nam |
| 3 | CNTT02 | nam |
| 4 | CNTT02 | nữ |
| 5 | CNTT02 | nữ |

```sql
SELECT lop, gioi_tinh
FROM sinh_vien
GROUP BY lop. gioi_tinh;
```

Kết quả: 

| lop | gioi_tinh |
| --- | --------- |
| CNTT01 | nam |
| CNTT02 | nam |
| CNTT02 | nữ  |


Khi ``GROUP BY`` với nhiều cột, SQL gom nhóm theo tổ hợp tất cả các cột

Do đó, tất cả các cột có giá trị bằng nhau mới được xem là một nhóm



## GROUP BY và hàm kết hợp

Đếm sĩ số theo từng lớp

| ID | lop | gioi_tinh |
| -- | ------| ----- |
| 1 | CNTT01 | nam |
| 2 | CNTT02 | nam |
| 3 | CNTT02 | nữ |
| 4 | CNTT02 | nữ |
| 5 | CNTT03 | nam |

```sql
SELECT lop, COUNT(*) AS "si_so"
FROM sinh_vien
GROUP BY lop;
```

Kết quả:

| lop | si_so
| -- | ------| 
| CNTT01 | 1 |
| CNTT02 | 3 |
| CNTT03 | 1 |


Thứ tự viết câu SQL: ``SELECT`` → ``FROM`` → ``GROUP BY``

Nhưng thứ tự thực hiện: ``FROM`` →  ``GROUP BY`` → ``SELECT``

- ``FROM``: lấy dữ liệu từ bảng

- ``GROUP BY``: gom nhóm

- ``SELECT lop``: chọn cột lớp

- ``COUNT``: đếm từng nhóm


#### Ví dụ khác

```sql
SELECT lop, gioi_tinh, COUNT(*) AS "so_luong"
FROM sinh_vien
GROUP BY lop, gioi_tinh;
```

Kết quả:

| lop | gioi_tinh | so_luong
| -- | ------| ----- |
| CNTT01 | nam | 1 |
| CNTT02 | nam | 1 |
| CNTT02 | nữ | 2 |
| CNTT03 | nam | 1 | 

#### Tại sao COUNT(*) chỉ ghi 1 lần?
 
``COUNT(*)`` là hàm tổng hợp có ý nghĩa là đếm số dòng của nhóm



## GROUP BY và DISTINCT

```sql
SELECT DISTINCT lop
FROM sinh_vien;
```

và 


```sql
SELECT lop 
FROM sinh_vien
GROUP BY lop;
```


Trong trường hợp này kết quả giống nhau

Nhưng muốn tính toán thì không thể sử dụng ``DISTINCT`` mà chỉ có thể dùng ``GROUP BY``


## GROUP BY với NULL

Trong ``GROUP BY`` thì ``NULL`` cũng tính là 1 nhóm


```sql
SELECT hoc_phi 
FROM sinh_vien
GROUP BY hoc_phi
ORDER BY hoc_phi
```

Giả sử 1 sinh viên chưa đóng học phí - 3 sinh viên (12000000) - 1 sinh viên (9000000)

Kết quả:

| hoc_phi |
| --- |
| 9000000 |
| 12000000|
| NULL |



## HAVING

Trước khi tìm hiểu ``HAVING`` nhìn vào ví dụ bên dưới 

```sql
--- Cho biết lớp nào có từ 2 sinh viên trờ lên và sĩ số của lớp đó

SELECT lop, COUNT(*) AS "si_so"
FROM sinh_vien
WHERE COUNT(*) >= 2 
GROUP BY lop;

--- ERROR
```

Đoạn SQL trên gây lỗi vì ``WHERE`` chạy nhưng ``GROUP BY`` chưa chạy nên không có ``COUNT(*)`` đề so sánh

``HAVING`` giúp giải quyết vấn đề này

```sql
SELECT lop, COUNT(*) AS so_luong
FROM sinh_vien
GROUP BY lop
HAVING COUNT(*) >= 2
ORDER BY so_luong;
```

> ``HAVING`` đứng sau ``GROUP BY``

## HAVING và WHERE

|  WHERE | HAVING |
| ------ | ------ |
| Lọc từng dòng dữ liệu | Lọc từng nhóm dữ liệu |
| Đứng trước GROUP BY | Đứng sau GROUP BY |
| Thường dùng điều kiện trên cột | Thường dùng điều kiện trên hàm tổng hợp |
| Không dùng trực tiếp COUNT(), SUM(), AVG() trong điều kiện thông thường | Có thể dùng COUNT(), SUM(), AVG() |


## Bộ tứ hoàn hảo: WHERE ... GROUP BY ... HAVING ... ORDER BY

| # | Họ và tên (`ho_ten`) | Lớp (`lop`) | Điểm trung bình (`diem_tb`) |
| :---: | :--- | :---: | :---: |
| 1 | Nguyễn Văn An | CNTT01 | 8.5 |
| 2 | Trần Thị Bình | CNTT01 | 7.0 |
| 3 | Vũ Minh Đức | CNTT01 | 8.0 |
| 4 | Lê Hoàng Cường | CNTT02 | 9.2 |
| 5 | Phạm Thu Dung | CNTT02 | 6.5 |
| 6 | Đỗ Thị Hoa | CNTT03 | 9.0 |

**Yêu cầu:** Tại mỗi lớp

- đếm số lượng sv có diem_tb >= 7

    - nếu số lượng < 2: dừng

    - nếu số lượng >= 2:

        - cho biết số lượng sinh viên thực tế

        - cho biết điểm trung bình của tất cả sinh viên

- Sắp xếp theo tên lớp tăng dần


```sql
SELECT 
    lop AS "Lớp",
    ROUND(AVG(diem_tb), 2) AS "Điểm trung bình",
    COUNT(*) AS "Số sinh viên"
FROM sinh_vien
WHERE diem_tb >= 7
GROUP BY lop
HAVING COUNT(*) >= 2
ORDER BY lop;
``` 




## BẪY 1: Dùng HAVING thay WHERE

Đừng dùng ``HAVING`` thay việc của ``WHERE`` 

Trong MySQL có thể dùng ``HAVING`` thay thế cho ``WHERE``

```sql
SELECT lop
FROM sinh_vien
HAVING lop = 'CNTT01';
```

Nếu trong DB có **498** sinh viên thuộc lớp ``CNTT02`` chỉ có **2** sinh thuộc lớp ``CNTT01``

- ``HAVING`` sẽ kéo toàn bộ 500 sinh viên sau đó bỏ 498 chậm hơn đáng kể

- ``WHERE`` sẽ lọc ngay từ đầu









