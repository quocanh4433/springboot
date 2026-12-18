## DỜI CON TRỎ

Bạn đóng vai người quản lí chi tiêu của khách hàng

| ma_gd | loai_gd | so_tien | 
| ------ | ------ | ------- | 
| GD001 | ăn uống   | 300 | 
| GD002 | mua sắm   | 400 | 
| GD003 | sức khỏe  | 100 |
| GD004 | du lịch   | NULL |
| GD005 | quà cáp   | 600 |

**Bạn cần biết:** Tổng tiền tích lũy tại mỗi giao dịch của khác hàng ?

```sql
SELECT 
    ma_gd,
    loai_gd,
    so_tien,
    SUM(so_tien) OVER(ORDER BY ma_gd) AS tong_tich_luy
FROM table_gd;
```

Kết quả: 

| ma_gd | loai_gd | so_tien | tong_tich_luy |
| ------ | ------ | ------- | ------------- |
| GD001 | ăn uống   | 300   | 300   |
| GD002 | mua sắm   | 400   | 700   | 
| GD003 | sức khỏe  | 100   | 800   |
| GD004 | du lịch   | NULL  | 800   |
| GD005 | quà cáp   | 600   | 1400  |

Điều này không có gì khó sau khi hiểu ``OVER()`` và ``OVER( ORDER...)``

**Nhưng yêu cầu mới là:** Tại mỗi giao dịch cho biết tổng chi tiêu của: 

- giao dịch hiện tại + 1 giao dịch trước đó

- giao dịch hiện tại + 2 giao dịch trước đó

- giao dịch hiện tại + 1 giao dịch tiếp theo

- giao dịch hiện tại + 2 giao dịch tiếp theo

- 1 giao dịch trước đó + 1 giao dịch tiếp theo


Lúc này cần có con trỏ để biết được hàng trước hoặc sau hàng hiện tại và ``ROWS BETWEEN`` giải quyết chuyện này

## Giao dịch hiện tại + 1 giao dịch trước đó

```sql
SELECT 
    ma_gd,
    loai_gd,
    so_tien,
    SUM(so_tien) OVER(
        ORDER BY ma_gd
        ROWS BETWEEN 1 PRECEDING AND CURRENT ROW
    ) AS tong
FROM table_gd;
```

Kết quả: 

| ma_gd | loai_gd | so_tien | tong  |
| ------ | ------ | ------- | ----- |
| GD001 | ăn uống   | 300   | 300   |
| GD002 | mua sắm   | 400   | 700   | 
| GD003 | sức khỏe  | 100   | 500   |
| GD004 | du lịch   | NULL  | 100   | 
| GD005 | quà cáp   | 600   | 600   |

``Giao dịch hiện tại + 2 giao dịch trước đó`` tương tự


## Giao dịch hiện tại + 1 giao dịch tiếp theo

```sql
SELECT 
    ma_gd,
    loai_gd,
    so_tien,
    SUM(so_tien) OVER(
        ORDER BY ma_gd
        ROWS BETWEEN CURRENT ROW AND 1 FOLLOWING
        -- LƯU Ý: thứ tự
        -- CURRENT ROW sau đó đến 1 FOLLOWING
    ) AS tong_tich_luy
FROM table_gd;
```

| ma_gd | loai_gd | so_tien | tong |
| ------ | ------ | ------- | ---- |
| GD001 | ăn uống   | 300   | 700   |
| GD002 | mua sắm   | 400   | 500   | 
| GD003 | sức khỏe  | 100   | 100   |
| GD004 | du lịch   | NULL  | 600   | 
| GD005 | quà cáp   | 600   | 600   |

``Giao dịch hiện tại + 2 giao dịch tiếp theo`` tương tự

## Giao dịch hiện tại + 1 giao dịch trước đó + 1 giao dịch tiếp theo

```sql
SELECT 
    ma_gd,
    loai_gd,
    so_tien,
    SUM(so_tien) OVER(
        ORDER BY ma_gd
        ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
    ) AS tong_tich_luy
FROM table_gd;
```

Kết quả:

| ma_gd | loai_gd | so_tien | tong |
| ------ | ------ | ------- | ---- |
| GD001 | ăn uống   | 300   | 700   |
| GD002 | mua sắm   | 400   | 800   | 
| GD003 | sức khỏe  | 100   | 500   |
| GD004 | du lịch   | NULL  | 700   | 
| GD005 | quà cáp   | 600   | 600   |
