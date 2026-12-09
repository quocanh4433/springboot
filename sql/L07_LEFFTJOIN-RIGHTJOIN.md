
> Ở bài ``INNER JOIN`` cho biết kết quả tất cả sinh viên có điểm
>
>
> ***Làm sao để biết sinh viên nào chưa có điểm?***

## LEFT JOIN

```sql
SELECT sv.ho_ten, d.diem
FROM sinh_vien sv
LEFT JOIN diem d ON sv.ma_sv = d.ma_sv;
```

Kêt quả trả về bao gồm sinh viên không có điểm nào


## RIGHT JOIN

Tương tự như câu query ở trên nhưng thay ``LEFT`` thành ``RIGHT``

```sql
SELECT sv.ho_ten, d.diem
FROM sinh_vien sv
RIGHT JOIN diem d ON sv.ma_sv = d.ma_sv;
```

Kết quả trả về sẽ bao gồm điểm mà không thuộc sinh viên nào


## Mối quan hệ LEFT và RIGHT JOIN

Ưu tiên học ``LEFT JOIN`` trước, vì nhưng bai toán ``RIGHT JOIN`` thì vẫn có thể giải bằng ``LEFT JOIN`` và ngược lại
