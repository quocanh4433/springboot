Có 2 bảng

```sql
CREATE TABLE sinh_vien (
    ma_sv VARCHAR(10) PRIMARY KEY,
    ho_ten VARCHAR(100)
);

CREATE TABLE diem (
    id SERIAL PRIMARY KEY,
    ma_sv VARCHAR(10) REFERENCES sinh_vien(ma_sv),
    diem NUMERIC(3,1)
);

```


## ON DELETE RESTRICT - KHÔNG THỂ XÓA - 🟢 `AN TOÀN`

```sql
-- HÀNG CHA BỊ XÓA THÌ HÀNG CON ĐI VỀ ĐÂU? ───────────────────────────
ma_sv VARCHAR(10) REFERENCES sinh_vien(ma_sv)
-- MẶC ĐỊNH: CHẶN, không cho xóa hàng cha khi còn hàng con trỏ về.
-- An toàn nhất, chính nó đã chặn tay bạn ở nửa đầu bài.


-- Tương đương
ma_sv VARCHAR(10) REFERENCES sinh_vien(ma_sv) ON DELETE RESTRICT
```

### Khi nào dùng?

🚀 `Nên dùng khi cần bảo vệ dữ liệu`

Một khách hàng đã có hóa đơn, bạn không thể xóa khách hàng và xóa cả hóa đơn


## ON DELETE CASCADE - 🔴 `CẨN THẬN KHI DÙNG`

```sql
ma_sv VARCHAR(10) REFERENCES sinh_vien(ma_sv) ON DELETE CASCADE
-- XÓA DÂY CHUYỀN: xóa sinh viên thì mọi dòng điểm tự đi theo.
-- ⚠ tiện đúng bằng mức nguy hiểm.
```

Nếu xóa sinh viên trong bảng `sinh_vien` thì điểm của sinh viên đó cũng bị xóa trong bảng `diem`  

### Khi nào dùng?

🚀 `Phù hợp với dữ liệu phụ thuộc`

Khi dữ liệu không thể tồn tại độc lập nếu dữ liêu cha bị xóa

Nếu bạn xóa giỏ hàng, các sản phẩm trong giỏ cũng không cần thiết


## ON DELETE SET NULL

🔵 `GIỮ DỮ LIỆU CON`

```sql
ma_sv VARCHAR(10) REFERENCES sinh_vien(ma_sv) ON DELETE SET NULL
-- GIỮ hàng con lại nhưng bỏ trống chỗ trỏ về. Chỉ dùng được khi cột đó
-- KHÔNG mang NOT NULL.
```

Ví dụ

```sql
DELETE FROM sinh_vien
WHERE ma_sv = 'SV001';
```

Thì ma_sv thành NULL nhưng điểm, id vẫn còn chỉ là không biết thuộc về sinh viên nào

| id | ma_sv | diem |
| -- | ----- | ---- |
| 1  |  NULL | 8.5  |
| 2  |	NULL | 9.0  |

`Điều kiện:` Cột ma_sv phải cho phép NULL, không được khai báo NOT NULL.

### Khi nào dùng?

🚀 `Phù hợp với quan hệ tùy chọn`

Một nhân viên nghỉ việc và xóa khỏi dự án. Nhưng không thể xóa cả dự án


## ON DELETE SET DEFAULT

```sql
ma_sv VARCHAR(10)
    REFERENCES sinh_vien(ma_sv)
    ON DELETE SET DEFAULT
```

Khi xóa bản ghi cha, khóa ngoại ở bảng con được đặt về giá trị DEFAULT.


## TỔNG HỢP

| Hành vi   |	Xóa cha	| Dữ liệu con |
| --------- | --------- | ----------- | 
| RESTRICT  | Bị chặn	| Giữ nguyên |
| CASCADE   | Được xóa	| Xóa theo |
| SET NULL	| Được xóa	| Giữ lại, FK = NULL |


