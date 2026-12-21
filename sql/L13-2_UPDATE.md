## UPDATE 

```sql
-- ② ĐỔI NHIỀU CỘT, VÀ DÙNG LẠI GIÁ TRỊ CŨ ────────────────────────────
UPDATE <bảng>
SET 
    <cột a> = <giá trị>, -- nhiều cột thì ngăn nhau bằng PHẨY
    <cột b> = <cột b> * 1.1 -- vế phải đọc được giá trị CŨ của chính nó
WHERE <điều kiện>; -- ⚠ thiếu dòng này = trúng cả bảng
```

Chỉ học phí lớp CNTT02 được cập nhật lại

```sql
UPDATE sinh_vien
SET hoc_phi = 15000000
WHERE lop = 'CNTT02';
```


Dọn trống 1 hàng - không xóa

```sql
UPDATE sinh_vien
SET 
    hoc_phi = NULL,
    lop = NULL
WHERE ma_sv = 'SV006';
```

SV006 thông tin trả thành NULL nhưng không xóa sinh viên nay khỏi bảng


## LỖI HAY GẶP

- **Quên điều kiện WHERE:**

Học phí toàn bộ bảng được cập nhật thành 3000

```sql
UPDATE sinh_vien
SET hoc_phi = 3000;
```

- **Vi phạm UNIQUE hoặc PK**

Nếu ``SV002`` đã tồn tại

```sql
UPDATE sinh_vien
SET ma_sv = 'SV002'
WHERE ma_sv = 'SV001';
```

- **UPDATE không có dòng nào được cập nhật**

```sql
UPDATE sinh_vien
SET hoc_phi = 5000
WHERE ma_sv = 'SV99999';
```

Không tồn tại SV9999

UPDATE 0 - Cũng không báo lỗi

Nên để đảm bảo đã cập nhật 

```sql
-- Bước 1: Kiểm tra những dòng sắp cập nhật
SELECT *
FROM sinh_vien
WHERE ma_sv = 'SV99999';

-- Bước 2: Nếu đúng, mới UPDATE
UPDATE sinh_vien
SET hoc_phi = 5000000
WHERE ma_sv = 'SV99999';
```


