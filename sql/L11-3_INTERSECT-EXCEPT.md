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