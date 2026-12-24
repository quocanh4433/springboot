## JSON Types 

| Data Type | Mức độ | Kích thước |
| --------- | ------ | ---------- |
| JSON | 🔵 `Nên biết`	| Thay đổi theo độ dài JSON | 
| JSONB (JSON Binary) | 🟢 `Quan trọng` |	Thay đổi theo độ dài JSON và overhead nội bộ |


## Trường hợp thực tế

| Data Type | Trường hợp sử dụng | Tại sao chọn? |
| --------- | ------------------ | ------------- |
|JSON |	Lưu JSON gốc cần giữ nguyên nội dung văn bản | Giữ nguyên khoảng trắng, thứ tự key và key trùng |
| JSONB	| Lưu cấu hình, thuộc tính sản phẩm, metadata |	Hỗ trợ xử lý và indexing hiệu quả hơn cho truy vấn |


## Trường hợp sử dụng JSON thay vi JSONB

Nếu cần giữ nguyên văn bản đầu vào như giữ lại khoảng trắng, key trùng, thứ tự key thì JSON phù hợp hơn

Ví dụ

```sql
CREATE TABLE events (
    id serial PRIMARY KEY,
    raw_meta json,
    meta jsonb
);

INSERT INTO events (raw_meta, meta)
VALUES (
    '{ "b" : 1, "a" : 2, "a" : 3 }',
    '{ "b" : 1, "a" : 2, "a" : 3 }'
);

SELECT raw_meta, meta FROM events;

-- raw_meta giữa nguyên chuỗi gốc

-- meta chuẩn hóa chỉ còn {"a": 3, "b": 1}

-- Cần chính xác thì sử dụng JSON
```

## Trường hợp sử dụng JSONB thay vì JSON

### Trường hợp 1: Lưu thông tin sản phẩm linh hoạt

```sql
INSERT INTO products (name, attributes)
VALUES
(
    'iPhone',
    '{"color": "black", "ram": "16GB", "storage": "512GB"}'
),
(
    'T-Shirt',
    '{"color": "white", "size": "XL", "material": "cotton"}'
);
```

Ở trường hợp này ``attributes`` vẫn có thể dùng JSON

Nhưng nếu người dùng truy vấn theo thuộc tính thương xuyên thì JSON không đáp ứng được vì

- PostgreSQL lưu nội dung JSON dưới dạng văn bản.

- Khi xử lý JSON, PostgreSQL cần phân tích nội dung văn bản.

Chuyển sang sử dụng JSONB

- PostgreSQL phân tích JSON ngay khi ghi dữ liệu.

- Lưu dưới dạng biểu diễn nhị phân đã được xử lý.

- Thuận lợi hơn cho việc truy vấn và indexing.


