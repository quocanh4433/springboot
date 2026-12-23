## UUID - Universally Unique Identifier (tạm dịch: Định danh duy nhất toàn cầu). 

🟢 `Quan trọng`

Nếu sử dung ``BIGINT`` tạo ID cho nhiều bảng dẫn đến trùng ID

Bảng A

| id | user |
| -- | ---- |
| 1  | A1   |
| 2  | A2   |

Bảng B

| id | user |
| -- | ---- |
| 1  | B1   |
| 2  | B2   |


> UUID tạo ID phân tán mà không cần bộ cấp ID tập trung

Bảng A-UUID

| id                                    | user |
| ------------------------------------- | ---- |
| 1ea3d64c-bc40-4cc3-84bb-6b11ee31e5c2  | A1   |
| a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11  | A2   |

Bảng B-UUID

| id                                    | user |
| ------------------------------------- | ---- |
| f47ac10b-58cc-4372-a567-0e02b2c3d479  | B1   |
| 6ba7b810-9dad-41d1-80b4-00c04fd430c8  | B2   |


```sql
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username    VARCHAR(100)
);

INSERT INTO users (username) VALUES ('John'); 
-- chỉ cần truyền usernam 
SELECT * FROM users;

-- id: 7d486ac6-8396-435c-9e7c-e52528f5f06c
-- username: John
```




## CÓ NHỮNG LOẠI UUID NÀO?

| Version |	Cách tạo                | Đặc điểm                                                  |
| ------- | ----------------------- | --------------------------------------------------------- |
| UUID v1 |	Timestamp + MAC address |	Có thể tiết lộ thông tin thời gian và địa chỉ node      |      
| UUID v3 |	Namespace + MD5         |	Cùng input cho cùng output                              |
| UUID v4 |	Random                  |	Ngẫu nhiên, phổ biến                                    |
| UUID v5 |	Namespace + SHA-1       |	Cùng input cho cùng output                              |
| UUID v6 |	Timestamp + Node        |	Sắp xếp tốt hơn v1                                      |
| UUID v7 |	Timestamp + Random      |	Có tính sắp xếp theo thời gian                          |
| UUID v8 |	Custom                  |	Cho phép định nghĩa cách tạo riêng                      |
