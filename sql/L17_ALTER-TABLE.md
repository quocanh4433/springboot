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


## THÊM RÀNG BUỘC VỚI BẢNG LỚN

```sql
ALTER TABLE sinh_vien
ADD CONSTRAINT sv_diem_hop_le
CHECK (diem_tb <= 10);
```

- Giả sử bảng 10 triệu dòng. 
- Trong đó có dòng diem_tb = -500, thêm CONSTRAINT thất bại. 
- Ảnh hưởng đến toàn bộ bảng


### `GIẢI PHÁP`

Thay vì kiểm tra toàn bộ dữ liệu cùng lúc. Chia làm 2 giai đoạn

`Giai đoạn 1:` Gắn CONSTRAINT nhưng chưa kiểm tra dữ liệu cũ

```sql
ALTER TABLE sinh_vien
ADD CONSTRAINT sv_diem_hop_le
CHECK (diem_tb <= 10) NOT VALID;
```

Bắt đầu thêm dữ liệu mới mà không bị gián đoạn

`Giai đoạn 2:` Kiểm tra dữ liệu cũ

```sql
ALTER TABLE sinh_vien
VALIDATE CONSTRAINT sv_diem_hop_le;
```

Nếu dữ liệu cũ không đạt thì tìm và cập nhật lại

> `ƯU ĐIỂM:` Thêm dữ liệu mới ngày mà không bị gián đoạn bởi dữ liệu cũ

## BẢNG TÓM TẮT

> Tin tốt: bộ lệnh rất ngắn, chép về dùng là được. 
>
> Tin xấu: mỗi lệnh đều có một cách hỏng riêng, và chỉ hỏng khi bảng đã có dữ liệu.

```sql
-- ① CỘT ─────────────────────────────────────────────────────────
ALTER TABLE sinh_vien ADD COLUMN email VARCHAR(120);
ALTER TABLE sinh_vien DROP COLUMN email; -- ⚠ mất dữ liệu vĩnh viễn
ALTER TABLE sinh_vien RENAME COLUMN ho_ten TO hoten;
ALTER TABLE sinh_vien ALTER COLUMN diem_tb TYPE NUMERIC(4,2);
-- Thêm/bỏ có điều kiện, để chạy lại nhiều lần không báo lỗi:
ALTER TABLE sinh_vien ADD COLUMN IF NOT EXISTS email VARCHAR(120);
ALTER TABLE sinh_vien DROP COLUMN IF EXISTS email;



-- ② RÀNG BUỘC TRÊN MỘT CỘT ──────────────────────────────────────
ALTER TABLE sinh_vien ALTER COLUMN sdt SET NOT NULL;
ALTER TABLE sinh_vien ALTER COLUMN sdt DROP NOT NULL; -- nới ra thì luôn được
ALTER TABLE sinh_vien ALTER COLUMN hoc_phi SET DEFAULT 12000000;
ALTER TABLE sinh_vien ALTER COLUMN hoc_phi DROP DEFAULT;



-- ③ RÀNG BUỘC CÓ TÊN ────────────────────────────────────────────
ALTER TABLE sinh_vien ADD CONSTRAINT uq_email UNIQUE (email);
ALTER TABLE sinh_vien ADD CONSTRAINT ck_diem CHECK (diem_tb BETWEEN 0 AND 10);
ALTER TABLE diem ADD CONSTRAINT pk_diem PRIMARY KEY (ma_sv, ma_lhp);
ALTER TABLE diem ADD CONSTRAINT fk_diem_sv
FOREIGN KEY (ma_sv) REFERENCES sinh_vien(ma_sv);
ALTER TABLE sinh_vien DROP CONSTRAINT uq_email;



-- ④ CẢ CÁI BẢNG ─────────────────────────────────────────────────
ALTER TABLE sinh_vien RENAME TO hoc_vien;

```

## RÀNG BUỘC

Khi bạn gắn `NOT NULL`, `UNIQUE` hay `FOREIGN KEY` lúc `CREATE TABLE`, bảng còn rỗng nên chẳng ai phản đối. 

Gắn cùng những thứ đó bằng `ALTER TABLE` thì khác hẳn: database phải đi `quét toàn bộ `dữ liệu đang có và hỏi từng hàng một “anh có tuân thủ luật mới này không?”. Chỉ cần một hàng trả lời không, cả câu lệnh bị hủy.