## INSERT INTO - thêm hàng

```sql
-- ① THÊM NHIỀU HÀNG BẰNG MỘT LỆNH ────────────────────────────────────
INSERT INTO 
    <bảng> 
    (<cột 1>, <cột 2>) 
VALUES
    ('hàng một', 1),
    ('hàng hai', 2); -- nhanh hơn nhiều lệnh rời, và cả cụm cùng vào
    
-- ⚠ cột và giá trị bắt cặp theo VỊ TRÍ, không theo tên. Đảo hai giá trị
-- CÙNG KIỂU cho nhau thì không ai báo lỗi, dữ liệu chỉ lặng lẽ sai chỗ.
```


```sql
INSERT INTO 
    sinh_vien 
    (ma_sv, ho_ten, lop)
VALUES 
    ('SV900', 'Hoàng Gia Bảo', 'CNTT04');
```

``LỖI HAY GẶP:``

- **Trùng khóa chính (PRIMARY KEY)**

Nếu SV600 đã tồn tại. Câu lên bênh dưới báo lỗi

```sql
INSERT INTO 
    sinh_vien 
    (ma_sv, ho_ten, lop)
VALUES 
    ('SV600', 'Bảo Bảo', 'CNTT04');
```

- **Sai số lượng ``VALUES``**

Bạn muốn insert 3 cột nhưng chỉ khai báo 2 values

```sql
INSERT INTO
    sinh_vien
    (ma_sv, ho_ten, lop)
VALUES
    ('SV400', 'Hoàng Gia Bảo');
```

- **Sai thứ tự cột và ``VALUES``**

Insert vào cột ma_sv và diem. Nhưng khai báo value là diem sau đó đến ma_sv

```sql
INSERT INTO
    sinh_vien
    (ma_sv, diem)
VALUES
    (8.0, 'SV400');
```

- Vi phạm UNIQUE

Giả sư email bao@gmail.com đã tồn tại

```sql
INSERT INTO
    sinh_vien
    (ma_sv, email)
VALUES
    ('SV450', 'bao@gmail.com');
```

- Vi phạm NOT NULL

```sql
INSERT INTO 
    sinh_vien 
    (ma_sv, ho_ten, lop)
VALUES 
    ('SV902', NULL, 'CNTT01');
```

- Vi phạm FOREIGN KEY

Giả sử lop tham chiếu đến bảng lop_hoc

```sql
INSERT INTO 
    sinh_vien 
    (ma_sv, ho_ten, lop)
VALUES 
    ('SV903', 'Nguyễn Văn C', 'CNTT99');
```

Lỗi:

Nếu CNTT99 không tồn tại trong bảng lop_hoc, PostgreSQL sẽ từ chối INSERT.