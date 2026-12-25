## DELETE

```sql
-- ④ RETURNING - nhìn tận mắt thứ vừa bị đụng vào ──────────────────────
DELETE FROM sinh_vien 
WHERE ma_sv = 'SV010' 
RETURNING *; -- trả về nguyên hàng vừa xóa: bản sao CUỐI CÙNG của nó, chép lại ngay
```

## LỖI HAY GẶP

- **Không có điều kiện WHERE**

```sql
DELETE FROM sinh_vien

-- Xóa toàn bộ bảng sinh_vien
```

- **Sai cú pháp**

```sql
DELETE * FROM sinh_vien -- DELETE không đi với *

-- Đúng là

DELETE FROM sinh_vien
```

- **Vi phạm khóa ngoại (Foreign Key)**

Giả sử có 2 bảng nối nhau bằng ma_sv và ma_sv SV001 có ở cả 2 bảng

- sinh_vien: chứa thông tin sinh viên

- ket_qua: diem của tưng sinh_vien

```sql
DELETE FROM sinh_vien
WHERE ma_sv = 'SV001'; 

-- ERROR: update or delete on table "sinh_vien" violates foreign key constraint
```

**Giải thích**

1. xác định ma_sv = SV001

2. kiểm tra các bảng có foreign key tham chiếu đền sinh_vien.ma_sv

3. nếu không thị xóa - nếu tồn tai báo lỗi