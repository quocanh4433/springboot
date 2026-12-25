> Khác với `CREATE TABLE` (tạo bảng mới)
>
> `ALTER TABLE` thay đổi cấu trúc 1 bảng đã có

## THÊM CỘT

Bạn đã có bảng `sinh_viên` gồm 3 cột ma_sv, ho_ten, diem_tb

Bây giờ bạn muốn thêm một cột dia_chi

```sql
ALTER TABLE sinh_vien
ADD COLUMN dia_chi VARCHAR(200);
```

Kết quả

| ma_sv | ho_ten | diem_tb | dia_chi |
| ----- | ------ | ------- | ------- |
| SV01  | An     |	8.5    | NULL    |
| SV02	| Bình   |	7.0    | NULL    |
| SV03	| Cường  |	9.0    | NULL    |


## THÊM RÀNG BUỘT MỚI

Giả sử bạn muốn thêm ràng buộc diem_tb không được lớn hơn 10

```sql
ALTER TABLE sinh_vien
ADD CONSTRAINT sv_diem_hop_le
CHECK (diem_tb <= 10);
```

Nếu trong bảng `sinh_vien` đã tồn tại `SV003` có điểm `12.0` thì thêm ràng buộc `thất bại` 
