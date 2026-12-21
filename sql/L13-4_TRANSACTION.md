## TRANSACTION

Tập hợp các câu lệnh SQL 

- Nếu tất cả câu lệnh thành công thi dữ liệu mới được lưu

- Nếu 1 trong các câu lệnh thất bại thì trả về dữ liệu bạn đầu

```sql
BEGIN;

-- SQL 1
-- SQL 2
-- SQL 3


-- Nếu tất cả câu lệnh thành công
COMMIT;


-- Nếu có câu lệnh thất bại
ROLLBACK;
```



