## RÀNG BUỘC VIẾT NGAY SAU KIỂU - COLUMN LEVEL

```sql
-- ① RÀNG BUỘC VIẾT NGAY SAU KIỂU - xếp chồng bao nhiêu cũng được ─────
CREATE TABLE <bảng> (
    <cột 1> VARCHAR(10) PRIMARY KEY,
    <cột 2> VARCHAR(100) NOT NULL UNIQUE, -- hai người gác một cột
    <cột 3> INTEGER DEFAULT 0 CHECK (<cột 3> >= 0) -- giá trị truyền vào <cột 3> lớn hơn 0. Nếu không truyền hoặc truyền DEFAULT thì dùng 0
); -- ⚠ cột CUỐI thì KHÔNG có dấu phẩy
```


```sql
CREATE TABLE products (
    id      VARCHAR(25) PRIMARY KEY,
    name    VARCHAR(100) NOT NULL UNIQUE,
    stock   INTEGER DEFAULT 0 CHECK (stock >= 0) 
);

-- stock >= 0 vẫn cho phép truyền NULL
```




## RÀNG BUỘC VIẾT Ở CUỐI - TABLE LEVEL

```sql
-- ② RÀNG BUỘC VIẾT Ở CUỐI - bắt buộc khi nó trải trên NHIỀU CỘT ──────
CREATE TABLE diem (
    ma_sv VARCHAR(10),
    ma_lhp VARCHAR(10),
    diem NUMERIC(3,1),


    PRIMARY KEY (ma_sv, ma_lhp), -- khóa chính GỘP hai cột
    FOREIGN KEY (ma_sv) REFERENCES sinh_vien(ma_sv),
    CONSTRAINT diem_trong_khoang CHECK (diem BETWEEN 0 AND 10)
);
```

Giải thích

- ``PRIMARY KEY (ma_sv, ma_lhp)`` mỗi sinh sv chỉ có 1 bản điểm cho 1 lớp học phần 

- ``FOREIGN KEY (ma_sv) REFERENCES sinh_vien(ma_sv): `` ma_sv tham chiều từ bảng sinh_vien

- ``CONSTRAINT diem_trong_khoang CHECK (diem BETWEEN 0 AND 10)`` diem năm trong khoảng 0 đến 10. **diem_trong_khoang** chỉ là tên để dễ dang thao tác sau này


> **KHUYẾN NGHỊ:**
> 
> - Sử dụng Colum Level cho cột đơn giản
>
> - Sử dụng Table Level cho kết nối các cột phức tạp


## KHÓA CHÍNH TỰ TĂNG

```sql
-- ③ KHÓA CHÍNH TỰ TĂNG - khỏi nghĩ mã mới mỗi lần thêm hàng ──────────
CREATE TABLE ghi_chu (
    id          INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    noi_dung    TEXT NOT NULL,
    tao_luc     TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
-- SERIAL là cách viết cũ, ngắn hơn, vẫn chạy: id SERIAL PRIMARY KEY
-- Cả hai tự sinh 1, 2, 3… và bạn KHÔNG liệt kê cột đó trong INSERT:
-- INSERT INTO ghi_chu (noi_dung) VALUES ('dòng đầu') RETURNING id;
```

Giải thích

- ``id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY``

    - id	Tên cột
    - INTEGER	Kiểu dữ liệu số nguyên 32-bit (4 bytes)
    - GENERATED ALWAYS AS IDENTITY	PostgreSQL tự động sinh giá trị
    - PRIMARY KEY	Đặt cột này làm khóa chính


