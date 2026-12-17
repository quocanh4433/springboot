
**Yêu cầu**: Cho biết 2 sinh có điểm cao nhất của mỗi lớp


- **Ý tưởng 1:** Dùng ``GROUP BY``

```sql
SELECT 
    lop,
    MAX(diem_tb)
FROM sinh_vien
GROUP BY lop;


-- Nhược điểm:

-- Biết điểm cao nhất nhưng không biết thuộc về ai

-- Không biết người thứ 2
```

- **Ý tưởng 2:** Dùng ``CTE``

```sql
WITH diem_tb_lop AS (
    SELECT 
        lop,
        MAX(diem_tb) AS max
    FROM sinh_vien
    GROUP BY lop
)

SELECT 
    ho_ten,
    lop,
    diem_tb
FROM sinh_vien sv
JOIN diem_tb_lop 
    ON sv.lop = diem_tb_lop.lop 
    AND sv.diem_tb = diem_tb_lop.max; 

-- Ưu điểm:

-- Có thông tin người điểm cao nhất lớp

-- Nhược diểm:

-- Không có thông tin người cao thứ 2 trong lớp
```


## WINDOW FUNCTIONS giải quyết vấn đề trên

- ``GROUP BY``: gom nhiều dòng thành 1 nhóm

- ``WINDOW FUNCTIONS``: tính toán trên từng nhóm nhưng vẫn giữ nguyên từng dòng dữ liệu


```sql
-- Trả về thông tin của 2 sinh viên có điểm cao nhất mỗi lớp
```