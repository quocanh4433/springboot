## ROW_NUMBER - Đánh số thứ tự từng dòng

```sql
SELECT
    ho_ten,
    lop,
    diem_tb,
    ROW_NUMBER() OVER (
        PARTITION BY lop 
        ORDER BY diem_tb DESC
    ) AS thu_tu
FROM sinh_vien sv;
```

Kết quả:

| ho_ten | lop     | diem_tb | thu_tu | 
| ------ | ------- | ------- | ------ |
| Nguyễn Văn An   | CNTT01 | 8.5 | 1 |
| Trịnh Gia Huy   | CNTT01 | 8.0 | 2 |
| Vũ Minh Đức     | CNTT01 | 8.0 | 3 |
| Trần Thị Bình   |	CNTT01 | 7.0 | 4 |
| Lê Hoàng Cường  | CNTT02 | 9.2 | 1 |
| Phạm Thu Dung   |	CNTT02 | 6.5 | 2 |
| Đỗ Thị Hoa      |	CNTT03 | 9.0 | 1 |


Lấy ra 2 người cao điểm nhất mỗi lớp sử dụng ``CTE``

Vân đề phát sinh tại lớp ``CNTT01`` cả Huy và Đức đều cùng 8 điểm

Nếu bằng điểm thì sắp xếp theo tên, vô lí nhưng chủ yếu đề thực hành

```sql
WITH xep_hang AS (
    SELECT
        ho_ten,
        lop,
        diem_tb,
        ROW_NUMBER() OVER (
            PARTITION BY lop 
            ORDER BY diem_tb DESC, ho_ten
        ) AS thu_tu
    FROM sinh_vien
)
SELECT * FROM xep_hang
WHERE thu_tu <= 2;
```

Giải thích: 

- ``PARTITION BY lop:`` Chia học sinh thành từng nhóm theo lớp.
- ``ORDER BY diem_tb DESC:`` Sắp xếp điểm từ cao xuống thấp trong từng lớp.
- ``ROW_NUMBER():`` Đánh số thứ tự từng học sinh từ 1 trở đi.

Kết quả:

| ho_ten | lop     | diem_tb | thu_tu | 
| ------ | ------- | ------- | ------ |
| Nguyễn Văn An   | CNTT01 | 8.5 | 1 |
| Vũ Minh Đức     | CNTT01 | 8.0 | 2 |
| Lê Hoàng Cường  | CNTT02 | 9.2 | 1 |
| Phạm Thu Dung   |	CNTT02 | 6.5 | 2 |
| Đỗ Thị Hoa      |	CNTT03 | 9.0 | 1 |