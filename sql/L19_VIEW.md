## VIEW đặt trên truy vấn 

```sql
CREATE VIEW <tên> AS <câu select>
-- Hoặc
CREATE OR REPLACE VIEW <tên> AS <câu select>
```

ví dụ: 


```sql
CREATE VIEW v_bang_diem AS 
SELECT 
    sv.ho_ten,
    m.mon,
    d.diem,
FROM diem d
JOIN sinh_vien sv ON sv.ma_sv = d.ma_sv
JOIN mon_hoc m ON d.ma_mon = m.ma_mon

-- Sau này nếu cần sử dụng tiếp phần query này

SELECT * FROM v_bang_diem ORDER BY ho_ten
```


## VIEW và CTE 

- `CTE` là `WITH <tên> AS ( <câu select> );`  tạo bảng tạm thời chỉ tồn tại trong một câu query

-  `VIEW` chỉ lưu câu truy vấn không lưu kết quả. 

> `VIEW` không làm ứng dụng nhanh hơn do bao nhiêu lần tương ứng với bấy nhiêu lần truy vấn

## WITH CHECK OPTION

TRÁNH thực hiện `UPDATE`, `INSERT`, `DELETE` thông qua `VIEW`

```sql
CREATE VIEW v_nhan_vien_it AS
SELECT *
FROM nhan_vien
WHERE phong_ban = 'IT';
WITH CHECK OPTION -- Thêm khi CREATE VIEW
```

Sau đó bạn thực hiện `INSERT` hoặc `UPDATE`

```sql
INSERT INTO v_nhan_vien_it
VALUES (4, 'Dung', 'HR', 2500);

-- Hoặc

UPDATE v_nhan_vien_it
SET phong_ban = 'HR'
WHERE id = 1;
```

Thì bảng gốc không bị thay đổi





## LỆNH THUỘC VIEW

### ① Sửa định nghĩa mà KHÔNG cần xóa đi tạo lại:

```sql
CREATE OR REPLACE VIEW v_bang_diem AS
SELECT ... ; -- xem luật ở bảng ngay bên dưới

-- CREATE OR REPLACE VIEW chỉ cho bạn THÊM cột vào CUỐI:
```

### ② Đổi tên VIEW, hoặc đổi tên MỘT CỘT của VIEW:

```sql
ALTER VIEW v_bang_diem RENAME TO v_bang_diem_hk1;
ALTER VIEW v_bang_diem RENAME COLUMN ho_ten TO ten_sinh_vien;
```

### ③ Xóa. IF EXISTS để chạy lại nhiều lần không báo lỗi:

```sql
DROP VIEW IF EXISTS v_bang_diem;
```

### ④ CASCADE: xóa luôn những VIEW khác đang dựa vào VIEW này.

```sql
-- Chỉ dùng khi bạn đã biết chắc danh sách đó gồm những ai.
DROP VIEW v_bang_diem CASCADE;
```


## BẪY VIEW SELECT *


```sql
CREATE VIEW v AS 
SELECT * FROM mon_hoc

-- Lúc này môn hoc gồm 2 cột: id | ten_mon

-- Sau đó bảng mon_hoc được thêm cột mo_ta

ALTER TABLE mon_hoc
ADD COLUMN mo_ta VARCHAR(200);

-- Nhưng VIEW v vẫn 2 cột 

-- Vì VIEW xác định ngay tại thời điểm chạy

-- Lúc này cần chạy lại query hoặc cập nhật thêm cột
```




