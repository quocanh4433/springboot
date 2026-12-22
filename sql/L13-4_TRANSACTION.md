## TRANSACTION

Tập hợp các câu lệnh SQL 

- Nếu tất cả câu lệnh thành công thi dữ liệu mới được lưu

- Nếu 1 trong các câu lệnh thất bại thì trả về dữ liệu bạn đầu

```sql
BEGIN;

-- SQL 1
-- SQL 2
-- SQL 3

-- Nếu có câu lệnh thất bại
ROLLBACK;

-- Nếu tất cả câu lệnh thành công
COMMIT;

```

Ví dụ:

```sql
BEGIN;
    UPDATE accounts 
    SET balance = balance - 100.00 
    WHERE name = 'Alice';
    SAVEPOINT my_savepoint;

    UPDATE accounts SET balance = balance + 100.00
    WHERE name = 'Bob';

    ROLLBACK TO my_savepoint; -- oops ... forget that and use Wally's account
    
    UPDATE accounts 
    SET balance = balance + 100.00
    WHERE name = 'Wally';
COMMIT;
```



