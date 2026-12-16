## KHUNG CƠ BẢN

```sql
SELECT <cột 1>, <cột 2>, <cột 3> FROM <bảng A>

UNION ALL -- ALL = giữ hết, kể cả hàng trùng

SELECT <cột 1>, <cột 2>, <cột 3> FROM <bảng B>

ORDER BY <cột> DESC -- ⚠ ORDER BY và LIMIT chỉ đặt được Ở CUỐI,
LIMIT 10; -- chúng áp lên TOÀN BỘ kết quả đã ghép
```


## THÊM CỘT NHÃN - để biết hàng nào đến từ nhánh nào

```sql
SELECT 
    ho_ten, 
    'Đang học' AS trang_thai 
FROM sinh_vien

UNION ALL

SELECT 
    ho_ten, 
    'Đã tốt nghiệp' AS trang_thai 
FROM cuu_sinh_vien;
-- ghép xong rồi thì KHÔNG còn cách nào biết hàng từ đâu ra nữa,
-- nên muốn biết thì phải tự dán nhãn TRƯỚC khi ghép
```

Kết quả: 

| ho_ten | trang_thai |
| ------ | ---------- |
| Nguyễn Văn An |   Đang học
| Trần Văn Bình |	Đang học
| Lê Văn Cường  |	Đã tốt nghiệp
| Phạm Văn Dũng |	Đã tốt nghiệp


## HAI BẢNG TÊN CỘT KHÁC HẲN NHAU - danh bạ toàn trường

```sql
SELECT 
    ho_ten, 
    email_dk AS email, 
    'Sinh viên' AS vai_tro 
FROM sinh_vien

UNION ALL

SELECT 
    ho_ten, 
    email, 
    'Giảng viên' 
FROM giang_vien;

-- ⚠ tên cột của bảng kết quả lấy từ nhánh ĐẦU TIÊN; nhánh dưới chỉ cần
-- ĐÚNG THỨ TỰ và ĐÚNG KIỂU, còn tên gì thì không ai hỏi tới
```

- Đặt bí danh cho cột email_dk thành email trong kết quả.
- ``AS vai_tro`` Tạo một cột mới có giá trị cố định là 'Sinh viên' cho tất cả các hàng từ bảng sinh_vien và 'Giảng viên' cho bảng giang_vien

Kết quả

| ho_ten | email | vai_tro |
| ------ | ----- | ------- |
| Nguyễn Văn An | an@gmail.com | Sinh viên |
| Lê Văn Cường | cuong@gmail.com | Giảng viên |


## BÁO CÁO CÓ DÒNG TỔNG CỘNG - chỗ bắt buộc phải dùng ALL

```sql
SELECT 
    lop, 
    COUNT(*) FROM so_luong 
GROUP BY lop

UNION ALL

SELECT 
    'TỔNG CỘNG', 
    COUNT(*) 
FROM sinh_vien;
-- dùng UNION trần ở đây là có ngày mất dòng tổng, vào đúng hôm nó
-- trùng khít với một dòng nhóm phía trên
```

**Giả sử:** có 3 lớp tổng cộng 16 sinh viên với số sinh viên tương ứng
- CNTT: 4 sinh viên
- Hóa: 5
- Sinh: 7

Khi chạy câu query gom nhóm theo lớp 

| lop | so_luong |
| --- | -------- |
| CNNT | 4 |
| Hóa | 5 |
| Sinh | 7 |

Thêm hàng 'TỔNG CỘNG' ở cuối bằng ``UNION ALL`` thì kết quả:

| lop | so_luong |
| --- | -------- |
| CNNT | 4 |
| Hóa | 5 |
| Sinh | 7 |
| TỔNG CỘNG | 16 |

Nhưng nếu thêm hàng 'TỔNG CỘNG' ở cuối bằng ``UNION`` thì kết quả:

| lop | so_luong |
| --- | -------- |
| TỔNG CỘNG | 16 |

**Tại sao chỉ còn lại hàng 'TỔNG CỘNG'?**







