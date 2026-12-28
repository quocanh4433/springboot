## XÁC ĐỊNH SỐ LƯỢNG BẢNG

`BOOK`

| Field | Type | Explain |
| ----- | ---- | ------- |
| id | UUIDv4 PRIMARY KEY | ID cho từng quyển sách |
| name | VARCHAR(256) NOT NULL | Tên sách |
| update_at | TIMESTAMPZ | Ngày cập nhật + múi giờ | 
| create_at | TIMESTAMPZ | Ngày tạo + múi giờ | 
    

`READER`

| Field | Type | Explain |
| ----- | ---- | ------- |
| id | UUIDv4 PRIMARY KEY | ID |
| name | VARCHAR(256) NOT NULL | Tên độc giả |
| phone | VARCHAR(11) | Số điện thoại |
| email | VARCHAR(256) | email |
| update_at | TIMESTAMPZ | Ngày cập nhật + múi giờ | 
| create_at | TIMESTAMPZ | Ngày tạo + múi giờ | 


`BOOK_LOANS`

Tại một thời điểm một người chỉ mượn được 1 quyển sách

Quan hệ 1 - 1

| Field | Type | Explain |
| ----- | ---- | ------- |
| id | UUIDv4 PRIMARY KEY | ID |
| reader_id | REFERENCES Reader(id) | Tham chiếu đến độc giả cụ thể |
| book_id | REFERENCES Book(id) | Tham chiếu đến sách cụ thể |
| borrow_date  | TIMESTAMPZ CURRENT_TIMESTAMPZ | Thời gian mượn sách |
| due_date | TIMESTAMPZ | Thời gian trả sách |
| return_date | TIMESTAMPZ | Ngày trả sách thự tế |
| update_at | TIMESTAMPZ | Ngày cập nhật + múi giờ | 
| create_at | TIMESTAMPZ | Ngày tạo + múi giờ | 



