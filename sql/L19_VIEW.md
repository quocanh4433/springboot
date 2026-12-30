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


## BẪY THÊM CỘT TRONG VIEW


```sql
CREATE VIEW v AS 
SELECT * FROM mon_hoc

-- Lúc này môn hoc gồm 2 cột: id | ten_mon

-- Sau đó bảng mon_hoc được thêm cột mo_ta

ALTER TABLE mon_hoc
ADD COLUMN mo_ta VARCHAR(200);

-- Nhưng VIEW vẫn 2 cột 

-- Vì VIEW xác định ngay tại thời điểm chạy

-- Lúc này cần chạy lại query hoặc cập nhật thêm cột
```

## BẪY THAY ĐỔI DATA TRONG VIEW

Bẫy ở trên là `VIEW` không xuất hiện cột mới dù trước đó đã thêm cột

Lần này `INSERT`, `UPDATE`, `DELETE` data có trong `VIEW`

```sql
-- VIEW
CREATE VIEW v_bang_diem AS
SELECT s.ma_sv, s.ho_ten, s.lop, s.diem_tb,
       m.ten_mon, l.hoc_ky, l.giang_vien, d.diem
FROM   diem d
JOIN   sinh_vien s    ON s.ma_sv  = d.ma_sv
JOIN   lop_hoc_phan l ON l.ma_lhp = d.ma_lhp
JOIN   mon_hoc m      ON m.ma_mon = l.ma_mon;


-- UPDATE
UPDATE diem SET diem = 10.0
WHERE  ma_sv = 'SV001' AND ma_lhp = 'LHP01';

SELECT ma_sv, ho_ten, ten_mon, diem
FROM   v_bang_diem
WHERE  ma_sv = 'SV001'
ORDER  BY ten_mon;


-- KẾT QUẢ: 
-- SV001 | Nguyễn Văn An | Cơ sở dữ liệu |10.0
```

Số lượng cột không đổi nhưng data có thể thay đổi

Vì

> `Cấu trúc VIEW (Schema):` Danh sách cột được xác định tại thời điểm tạo VIEW.
>
> `Dữ liệu VIEW (Data)`: Được truy vấn từ bảng gốc tại thời điểm SELECT.

## Quy trình đúng khi phải đổi kiểu một cột đang có VIEW bám vào

```sql
-- ① LƯU LẠI định nghĩa hiện tại của mọi VIEW đang bám vào bảng.
-- Chép kết quả ra một file trước khi làm bất cứ điều gì khác:
-- definition: Câu lệnh SELECT dùng để định nghĩa VIEW.
SELECT viewname, definition
FROM pg_views
WHERE schemaname = current_schema();


-- ② Xóa những VIEW đang cản đường:
-- Nếu một VIEW khác đang sử dụng v_bang_diem, PostgreSQL có thể không cho xóa.
-- Không nên tùy tiện dùng: DROP VIEW v_bang_diem CASCADE;. Vì CASCADE có thể xóa luôn những VIEW khác phụ thuộc vào nó.
DROP VIEW v_bang_diem;


-- ③ Giờ mới đổi được kiểu:
ALTER TABLE sinh_vien ALTER COLUMN diem_tb TYPE NUMERIC(4,2);


-- ④ Dựng lại VIEW từ định nghĩa đã lưu ở bước ①:
CREATE VIEW v_bang_diem AS
SELECT ... ;


-- Muốn xem định nghĩa của đúng MỘT view thì dùng:
-- pg_get_viewdef()	Hàm hệ thống lấy định nghĩa của VIEW
-- ::regclass	Ép kiểu chuỗi tên đối tượng sang kiểu regclass
-- true	Yêu cầu định dạng kết quả dễ đọc hơn (pretty-print)
SELECT pg_get_viewdef('v_bang_diem'::regclass, true);
```

>Danh sách kiểm tra trước khi sửa một bảng đang chạy:
>
>① Sao lưu. Không phải nghi thức cho có, DROP COLUMN không có nút hoàn tác nào khác.
>
>② Xem ai đang phụ thuộc. Cứ thử chạy câu DROP hoặc ALTER TYPE và đọc dòng DETAIL: Database sẽ liệt kê giúp bạn.
>
>③ Chạy thử trên bản sao của database, không phải trên bản thật.
>
>④ Bọc trong transaction khi chạy thật: BEGIN → lệnh → kiểm tra → COMMIT (hoặc ROLLBACK nếu thấy sai).
>
>⑤ Không bao giờ gõ CASCADE theo phản xạ chỉ vì database vừa gợi ý nó trong dòng HINT. Dòng HINT đó nói cho bạn biết có cách, chứ không nói rằng nên làm.




