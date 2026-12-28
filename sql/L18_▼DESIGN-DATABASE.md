## Nhận diện mối quan hệ

Đề nhận biết mối quan hệ cần trả lời từ 2 phía

| A → B: một A có mấy B? | B → A: một B thuộc mấy A? |	Kết luận | Cần mấy bảng |
| ---------------------- | ------------------------- | --------- | ------------ |
| Một |	Một | 1 - 1 | 2 bảng (hoặc gộp làm 1) |
| Nhiều | Một |	1 - N |	2 bảng, khóa ngoại ở phía nhiều |
| Nhiều | Nhiều | N - N | 3 bảng, thêm bảng trung gian |

## MỘT - NHIỀU 

```sql
-- Một đơn hàng thuộc bao nhiêu khách hàng: MỘT

-- Một khách hàng có bao nhiêu đơn hàng: NHIỀU 

CREATE TABLE DonHang (
    don_hang_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    khach_hang_id       UUID NOT NULL REFERENCES KhachHang(khach_hang_id),
    create_at           TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Nếu muốn sử dụng UUIDv7 thay gen_random_uuid() thành uuidv7()

```

## MỘT - MỘT

Giả sử mỗi đơn hàng chỉ được áp 1 mã giảm giá và sao khi sử dụng mã giảm giá mất hoàn toàn

```sql
-- Một đơn hàng có thể áp bao nhiêu mã giảm giá: MỘT

-- Một mã giảm giá áp cho bao nhiêu đơn hàng: MỘT 

CREATE TABLE DonHang (
    don_hang_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    khach_hang_id       UUID NOT NULL REFERENCES KhachHang(khach_hang_id),
    ma_giam_gia_id      UUID NOT NULL UNIQUE REFERENCES MaGiamgia(ma_giam_gia_id),
    create_at           TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- UNIQUE: mã giảm giá chi tôn tai duy nhất

```

## NHIỀU - NHIỀU 

```sql
-- Một đơn hàng có bao nhiêu sản phẩm: NHIỀU

-- Một sản phẩm có trong bao nhiêu đơn hàng: NHIỀU

-- Cần bảng trung gian ChiTietDonHang

-- Bảng này thiết kế để lưu từng sản phẩm thuộc đơn hàng nào

CREATE TABLE  ChiTietDonHang (
    chi_tiet_don_hang_id    UUID DEFAULT gen_random_uuid(),
    don_hang_id             UUID REFERENCES DonHang(don_hang_id),
    san_pham_id             UUID REFERENCES SanPham(san_pham_id), 
    so_luong                INT NOT NULL CHECK (so_luong > 0),
    gia_ban                 INT NOT NULL
    create_at               TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY(don_hang_id, san_pham_id)
-- ↑  Composite Primary Key (khóa chính tổng hợp).

-- Thay vì ChiTietDonHang_ID BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY

-- Lấy PRIMARY KEY(don_hang_id, san_pham_id) làm khóa chính bớt cột lại

-- Mỗi cách đều có ưu nhược điểm riêng
);
```

Trong bảng `ChiTietDonHang` có cột `gia_ban`. 

**Tại sao không sử dụng giá bán trong bảng SanPham mà lại tạo thêm cột gia_ban trong bảng ChiTietDonHang?**

→ cột `gia_ban` trong bảng `ChiTietDonHang` là để chốt giá bán tại thời điểm mua

→ nếu sao này sản phẩm đó có tăng/giảm giá thì không làm sai lệch hóa đơn cũ


