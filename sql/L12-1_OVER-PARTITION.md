## OVER: Xác định phạm vi cửa sổ

```sql
SELECT
    ho_ten,
    diem_tb,
    AVG(diem_tb) OVER () AS diem_tb_toan_truong
FROM sinh_vien;

-- OVER (): xác định phạm vi toàn bảng

-- Nói theo văn xuôi

-- "Lấy ra ho_ten, diem_tb, đồng thời tính điểm trung bình của toàn TRƯỜNG và hiển thị trên mỗi dòng"
```

## PARTITION BY: chia dữ liệu thành nhóm 

```sql
SELECT
    ho_ten,
    lop,
    diem_tb,
    AVG(diem_tb) OVER (
        PARTITION BY lop
    ) AS diem_tb_lop
FROM sinh_vien;

-- Nói theo văn xuôi

-- "Lấy ra ho_ten, diem_tb, điểm trung bình của LỚP và hiển thị trên mỗi dòng"
```

## OVER và PARTITION với nhiều cột

```sql
SELECT 
    ho_ten, 
    lop,
    diem_tb,
    ROUND(AVG(diem_tb) OVER (PARTITION BY lop), 2) AS tb_lop,

    ROUND(AVG(diem_tb) OVER (), 2) AS tb_toan_truong,

    COUNT(*) OVER (PARTITION BY lop) AS si_so,
    
    MAX(diem_tb) OVER (PARTITION BY lop) AS cao_nhat_lop
FROM sinh_vien;
```

**LƯU Ý:**

``ROUND()`` bọc toàn bộ ``OVER()`` và ``PARTITION()``

## CÁCH VIẾT GỌN HƠN

Viết gọn ví dụ trên bằng cách thêm từu khóa ``WINDOW``

```sql
SELECT 
    ho_ten, 
    lop,
    diem_tb,
    ROUND(AVG(diem_tb) OVER w, 2) AS tb_lop,
    ROUND(AVG(diem_tb) OVER (), 2) AS tb_toan_truong,
    COUNT(*) OVER w AS si_so,
    MAX(diem_tb) OVER w AS cao_nhat_lop
FROM sinh_vien
WINDOW w AS (PARTITION BY lop);
```


## OVER với PARTITION gom nhóm nhiều cột cùng một lúc

```sql
SELECT 
    ho_ten, 
    lop, 
    gioi_tinh,
    diem_tb,
    AVG(diem_tb) OVER (PARTITION BY lop, gioi_tinh) AS tb_nhom
FROM sinh_vien;

-- Theo văn xuôi:

-- Lấy ho_ten, lop, gioi_tinh, diem_tb của từng sinh viên

-- Đồng thời, tính điểm trung bình của nhóm sinh viên có cùng điểm và giới tính

-- Sau đó, hiển thị kết quả trên từng dòng sinh viên
```

## BẪY ORDER() và OVER(ORDER...)

```sql
-- 1. OVER() không ORDER
SELECT 
    ho_ten, 
    hoc_phi,
    SUM(hoc_phi) OVER() AS tong
FROM sinh_vien;


-- 2. OVER() có ORDER
SELECT 
    ho_ten, 
    hoc_phi,
    SUM(hoc_phi) OVER(ORDER BY ma_sv) AS tong
FROM sinh_vien;s
```

Giả sử có bảng

| ma_sv | ho_ten | hoc_phi     | 
| ------ | ------ | ------- | 
| SV001 | Nguyễn Văn An   | 3000 | 
| SV002 | Trịnh Gia Huy   | 4000 | 
| SV003 | Vũ Minh Đức     | 1000 |


**Kết quả 1: OVER() không ORDER**

| ho_ten | hoc_phi | tong   |
| ------ | ------ | ------- | 
| Nguyễn Văn An   | 3000 | 8000 |
| Trịnh Gia Huy   | 4000 | 8000 |
| Vũ Minh Đức     | 1000 | 8000 |

Cột ``tong`` là học phí của toàn trường


**Kết quả 2: OVER() có ORDER**

| ho_ten | hoc_phi | tong   |
| ------ | ------ | ------- | 
| Nguyễn Văn An   | 3000 | 3000 |
| Trịnh Gia Huy   | 4000 | 7000 |
| Vũ Minh Đức     | 1000 | 8000 |

Cột ``tong`` là học phí cộng dồn

> **Nó giúp trả lời câu hỏi đến sinh viên này thì thu được bao nhiêu ?** 
>
>
>Vì khi thực hiện ``ORDER`` trong ``OVER()`` PostgreSQL hiểu là bạn muốn thực hiện phép cộng trong cửa sổ từ đầu bản đến cuối bảng nên có phép cộng dồn
