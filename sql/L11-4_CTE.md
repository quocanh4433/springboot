## CTE giải quyết vấn đề gì

Quay lại ví dụ ở bài trước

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

Câu Subquery chỉ sử dụng đúng 1 lần trong ``JOIN`` muốn sử dụng tiếp phải chép ra 2 lần

``CTE (Common Table Expression)`` giải quyết vấn đề này chỉ với từ khóa ``WITH`` 

```sql
WITH ten_cte AS (
    SELECT ...
    FROM ...
    WHERE ...
)
SELECT *
FROM ten_cte;
```


## ỨNG DỤNG

Thay vì viết 2 câu subquery để so sánh điểm sinh viên hiện tại và cưu sinh viên thì sử dung CTE

```sql
WITH diemtb (
    SELECT 
        lop, 
        AVG(diem_tb) AS diem_tb_lop -- ← mắt bạn phải nhảy vào đây trước
    FROM sinh_vien
    GROUP BY lop
)

SELECT 
    ho_ten,
    lop,
    'Đang học' AS trang_thai
FROM sinh_vien sv
INNER JOIN diemtb ON diemtb.lop == sv.lop
WHERE sv.diem_tb >= diemtb.diem_tb_lop

UNION ALL

SELECT 
    ho_ten,
    lop,
    'Đã tốt nghiệp'
FROM cuu_sinh_vien csv
INNER JOIN diemtb ON diemtb.lop == csv.lop
WHERE csv.diem_tb >= diemtb.diem_tb_lop;
```