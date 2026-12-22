## NUMBERIC TYPE

| Data Type | Mức độ | Kích thước |
| --------- | ------ | ---------- |
| SMALLINT | 🟢 `Quan trọng`  | 16 bit = 2 byte |  
| INTEGER / INT | 🟢 `Quan trọng`  | 32 bit = 4 byte | 
| BIGINT | 🟢 `Quan trọng`  | 64 bit = 8 byte | 
| DECIMAL(p,s) | 🟢 `Quan trọng`  | Biến đổi | 
| NUMERIC(p,s) | 🟢 `Quan trọng`  | Biến đổi |
| REAL | 🔵 `Nên biết`  | 32 bit = 4 byte |
| DOUBLE PRECISION | 🔵 `Nên biết`  | 64 bit = 8 byte |
| SERIAL | 🔵 `Nên biết`  | Dựa trên INTEGER | 
| BIGSERIAL | 🔵 `Nên biết`  | Dựa trên BIGINT | 
| SMALLSERIAL | ⚪ `Xem thêm`  | Dựa trên SMALLINT |

## Trường hợp thực tế

| Data Type | Trường hợp sử dụng | Tại sao chọn? |
| --------- | ------------------ | ------------- |
| SMALLINT | Tuổi, số lượng nhỏ, trạng thái dạng số | Tiết kiệm bộ nhớ khi miền giá trị nhỏ |
| INTEGER | ID, số lượng sản phẩm, số lượt truy cập | Cân bằng giữa dung lượng và phạm vi giá trị |	
| BIGINT | ID hệ thống lớn, số giao dịch | Phạm vi lớn hơn INTEGER |
| NUMERIC(15,2) / DECIMAL(15, 2) | Tiền lương, giá sản phẩm, số dư | Chính xác thập phân, tránh sai số dấu phẩy động |
| REAL | Dữ liệu đo lường không cần độ chính xác cao | Tiết kiệm bộ nhớ hơn DOUBLE PRECISION |
| DOUBLE PRECISION | Tọa độ, tính toán khoa học | Độ chính xác cao hơn REAL |
| SERIAL | ID tự tăng | Tự động tạo giá trị ID |
| BIGSERIAL | ID tự tăng cho bảng lớn | Phạm vi ID lớn hơn SERIAL |

Ví dụ:

```sql
CREATE TABLE san_pham (
    id      BIGSERIAL PRIMARY KEY,
    price   NUMERIC(12, 2)
);
```
		
## Ghi nhớ trong Backend Java + PostgreSQl

- PostgreSQL: DECIMAL hoặc NUMERIC.

- Java: BigDecimal.

- PostgreSQL: không dùng REAL hoặc DOUBLE PRECITION để biểu diễn số tiền 

- Java: không dùng float hoặc double để biểu diễn số tiền 

Vì sao:

```sql
SELECT 0.1::REAL + 0.2::REAL

-- Kết quả: 0.3

-- Nhưng thực tế: 0.30000001192092896

-- Những sai số nhỏ này tích lũy qua nhiều phép tính
```

Đối với Java: BigDecimal và Postgre: DECIMAL

```sql
SELECT 0.1::DECIMAL + 0.2::DECIMAL

-- Kết quả: 0.3 

-- Không có sai số phía sau
```
		
		
		
		

