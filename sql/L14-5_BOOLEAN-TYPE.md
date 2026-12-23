## BOOLEAN - 1 Byte (8 Bit) - 🟢 `Quan trọng`

Giá trị ``TRUE``, ``FALSE`` và ``NULL``  

```sql
CREATE TABLE user (
    id          SERIAL PRIMARY KEY,
    is_admin    BOOLEAN
);
```

| is_admin | bits |
| -------- | ---- |
| TRUE   | ``00000001`` | 
| FALSE  | ``00000000`` |
| NULL   | Được đánh dấu bằng NULL bitmap | 