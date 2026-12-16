## INTERSECT

``UNION`` nối 2 bảng phần giao nhau chỉ lấy 1

``INTERSECT`` nối 2 bảng chỉ lấy phần giao nhau

Cho 2 bảng

Bảng A:

| lop | so_luong |
| --- | -------- |
| CNNT | 4 |
| Hóa | 5 |

Bảng B:

| lop | so_luong |
| --- | -------- |
| Kế toán | 10 |
| Hóa | 5 |

```sql
SELECT lop, so_luong 
FROM TableA 

INTERSECT 

SELECT lop, so_luong  
FROM TableB
```

Kết quả: 

| lop | so_luong |
| --- | -------- |
| Hóa | 5 |


## EXCEPT: giữ phần RIÊNG của nhánh TRÊN

```sql
SELECT lop, so_luong 
FROM TableA 

EXCEPT 

SELECT lop, so_luong  
FROM TableB
```

Giữ phần RIÊNG của TableA, kết quả: 

| lop | so_luong |
| --- | -------- |
| CNNT | 4 |


## THỰC HÀNH ĐỌC CÂU QUERY


```sql
SELECT 
    s.ho_ten, 
    s.lop, 
    s.diem_tb
FROM sinh_vien s
JOIN (
    SELECT 
        lop, 
        AVG(diem_tb) AS diem_tb_lop -- ← mắt bạn phải nhảy vào đây trước
    FROM sinh_vien
    GROUP BY lop
) t ON s.lop = t.lop
WHERE s.diem_tb > t.diem_tb_lopb;
```

1. Nhìn vào Subquery trước

    - Gom nhóm học sinh theo lớp
    - Sau đó, tính điểm trung bình theo lớp (diem_tb_lop)

2. Nối bảng vừa tạo với bảng sinh_vien theo lớp 

3. Lọc ra sinh viên có điểm trung bình >= diem_tb_lop


