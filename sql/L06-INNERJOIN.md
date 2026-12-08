## INNER JOIN - Ghép bảng

> ``INNER JOIN`` ghép với bảng nào
> ``ON`` ghép với quy tắc nào

Nhìn vào cấu SQL phía dưới:

```sql
SELECT sinh_vien.ho_ten, diem.ma_lhp, diem.diem
FROM sinh_vien
INNER JOIN diem ON sinh_vien.ma_sv = diem.ma_sv;
```

Lệnh trên đọc như sau:

- Từ bảng ``sinh_vien``

- Ghép với bảng ``diem``

- Theo quy tắc là ``ma_sv`` của 2 bảng giống nhau

- Bảng kết quả nhận về 3 cột:

    - ``ho_ten`` từ bảng ``sinh_vien``
    - ``ma_lhp`` từ bảng ``diem``
    - ``diem`` từ bảng ``diem``




## INNER JOIN - Nhiêu bảng

Nếu cần ghép nhiều bảng với nhau

```sql  
SELECT sinh_vien.ho_ten, mon_hoc.ten_mon, lop_hoc_phan.hoc_ky, diem.diem
FROM sinh_vien
INNER JOIN diem ON sinh_vien.ma_sv = diem.ma_sv
INNER JOIN lop_hoc_phan ON diem.ma_lhp = lop_hoc_phan.ma_lhp
INNER JOIN mon_hoc ON lop_hoc_phan.ma_mon = mon_hoc.ma_mon
ORDER BY sinh_vien.ho_ten;
```



## INNER JOIN - WHERE

```sql
--- Sử dụng INNER JOIN

SELECT sv.ho_ten, di.diem
FROM sinh_vien sv
INNER JOIN diem di ON di.ma_sv = sv.ma_sv;
```

```sql
--- Sử dụng WHERE

SELECT sv.ho_ten, di.diem
FROM sinh_vien sv, diem di
WHERE sv.ma_sv = di.ma_sv;
```

Hai câu lệnh trên đều cho kết quả như nhau nhưng. 

Không nên dùng ``WHERE`` để nối bảng vì:

> Dễ tạo Cartesian Product ngoài ý muốn:
```sql
SELECT sv.ho_ten, d.diem
FROM 
    sinh_vien sv, 
    diem d, 
    lop_hoc_phan lhp
WHERE sv.ma_sv = d.ma_sv;

-- Khai báo 3 bảng nhưng chỉ đặt điều kiện 2 bảng

-- Sau khi kết hợp bảng sv và bảng điểm - sẽ tiếp tục kết hợp tất cả với bảng lhp

-- Gải sử: 100 sv có điểm , 10 lớp học phần

-- Có thể sinh ra 1000 dòng
```

Trong khi đó với ``INNER JOIN`` nếu thiêu điều kiện sẽ báo lỗi


```sql
SELECT sv.ho_ten, m.ten_mon, d.diem
FROM diem d
INNER JOIN sinh_vien sv ON d.ma_sv = sv.ma_sv
INNER JOIN lop_hoc_phan m


-- Lúc này sẽ báo lỗi do INNER JOIN lop_hoc_phan m không có ON 
```


> Khó phân biệt điều kiện WHERE lọc và WHERE kết nối:
```sql
SELECT sv.ho_ten, d.diem
FROM diem d
WHERE sv.ma_sv = d.ma_sv
    AND d.diem >= 8
    AND d.ma_lhp = 'LHP01';
```

Nên viết thành đề phần biệt được:
    - ``INNER JOIN``: để nối bảng
    - ``WHERE``: lọc

```sql
SELECT sv.ho_ten, d.diem
FROM diem d
INNER JOIN sinh_vien sv ON d.ma_sv = sv.ma_sv
WHERE d.diem >= 8 AND d.ma_lhp = 'LHP01'
```



> Khó thay thế các loại JOIN khác:

``WHERE`` có thể thay thế ``INNER  JOIN`` và ``CROSS JOIN`` nhưng không thẻ thay thế các ``JOIN`` khác




## Khung xương

```sql
SELECT     <alias>.<cột>, <alias>.<cột>   -- luôn ghi tiền tố cho dễ đọc
FROM       <bảng bắt đầu>     <alias>
INNER JOIN <bảng ghép thêm>   <alias> ON <alias>.<cột> = <alias>.<cột>
INNER JOIN <bảng ghép tiếp>   <alias> ON ...   -- N bảng thì cần N-1 dòng ON
WHERE      ...      -- lọc HÀNG, chạy SAU khi các bảng đã ghép xong
GROUP BY   ...      -- gom NHÓM trên bảng đã ghép
HAVING     ...      -- lọc NHÓM
ORDER BY   ...      -- sắp xếp cuối cùng

-- Từ khóa AS trước alias có thể bỏ:  FROM sinh_vien sv  tương đương với FROM sinh_vien AS sv
-- INNER JOIN và JOIN là một; viết đủ chữ INNER cho khỏi lẫn với LEFT JOIN ở bài sau.
```


- ``SELECT ... JOIN``: ghép

- ``WHERE``: lọc

- ``GROUP BY``: nhóm

- ``ORDER``: sắp xếp


