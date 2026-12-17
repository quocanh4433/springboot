## RANK – Xếp hạng có bỏ qua thứ hạng

**Ý nghĩa:** Xếp hạng dựa trên giá trị. Nếu nhiều dòng bằng nhau thì chúng có cùng thứ hạng. Thứ hạng tiếp theo sẽ bị bỏ qua.


```sql
SELECT
    ho_ten,
    lop,
    diem_tb,
    RANK() OVER (
        PARTITION BY lop 
        ORDER BY diem_tb DESC
    ) AS xep_hang
FROM sinh_vien sv;
```

Kết quả:

| ho_ten | lop     | diem_tb | xep_hang | 
| ------ | ------- | ------- | ------ |
| Nguyễn Văn An   | CNTT01 | 8.5 | 1 |
| Trịnh Gia Huy   | CNTT01 | 8.0 | 2 |
| Vũ Minh Đức     | CNTT01 | 8.0 | 2 |
| Trần Thị Bình   |	CNTT01 | 7.0 | 4 |
| Lê Hoàng Cường  | CNTT02 | 9.2 | 1 |
| Phạm Thu Dung   |	CNTT02 | 6.5 | 2 |
| Đỗ Thị Hoa      |	CNTT03 | 9.0 | 1 |

Trịnh Gia Huy và Vũ Minh Đức cùng đạt 8.0 điểm nên cả hai cùng xếp hạng 2 nên bỏ qua hạng 3
