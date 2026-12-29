## XÁC ĐỊNH SỐ LƯỢNG BẢNG

### `📚 BOOK`

| Field | Type | Explain |
| ----- | ---- | ------- |
| id | UUIDv4 PRIMARY KEY | ID cho từng quyển sách |
| name | VARCHAR(256) NOT NULL | Tên sách |
| author | VARCHAR(256) | Tên tác giả |
| publication_year | SMALLINT | Thời gian xuất bản |
| quantity | INT NOT NULL DEFAULT 0 CHECK >= 0 | Số lượng sách còn trong thư viện |
| updated_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày cập nhật + múi giờ | 
| created_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày tạo + múi giờ |

`Vấn đề đã cải thiện sau khi xem lại:` 

- Nếu thư viện lớn cần tách cột ***author*** thành bảng riêng

- Cột ***quantiy*** nên mặc định 0 và đảm bảo không âm

- Bổ sung cột ***publication_year*** sử dụng SMALL INT 

```sql
CREATE TABLE BOOK (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name              VARCHAR(256) NOT NULL,
    author            VARCHAR(256),
    publication_year  SMALLINT,
    quantity          INT NOT NULL DEFAULT 0 CHECK (quantity >= 0),
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```
    

### `📚 READER`

| Field | Type | Explain |
| ----- | ---- | ------- |
| id | UUIDv4 PRIMARY KEY | ID |
| name | VARCHAR(256) NOT NULL | Tên độc giả |
| phone | VARCHAR(20) NOT NULL | Số điện thoại |
| email | VARCHAR(256) NOT NULL UNIQUE | email |
| dateofbirth | DATE | Ngày sinh |
| updated_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày cập nhật + múi giờ | 
| created_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày tạo + múi giờ | 

`Vấn đề đã cải thiện sau khi xem lại:` 

- Ba cột ***name***, ***phone***, ***email*** bổ sung NOT NULL

- Hai cột ***updated_at***, ***created_at*** bổ sung NOT NULL và để giờ mặc định NOW

- Bổ sung thêm côt ***dateofbirth***

```sql
CREATE TABLE READER (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(256) NOT NULL,
    phone       VARCHAR(20) NOT NULL,
    email       VARCHAR(100) NOT NULL UNIQUE,
    dateofbirth DATE,
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### MƯỢN SÁCH 

| Field | Type | Explain |
| ----- | ---- | ------- |
| id | UUIDv4 PRIMARY KEY | ID |
| reader_id | NOT NULL REFERENCES Reader(id) | Tham chiếu đến độc giả cụ thể |
| book_id | NOT NULL REFERENCES Book(id) | Tham chiếu đến sách cụ thể |
| borrow_date  | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Thời gian mượn sách |
| due_date | TIMESTAMPTZ NOT NULL | Thời gian trả sách |
| return_date | TIMESTAMPTZ | Ngày trả sách thự tế |
| updated_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày cập nhật + múi giờ | 
| created_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày tạo + múi giờ | 

`LỖI THIẾT KẾ Ở TRÊN`

User A mượn 3 quyển sách trong cùng một đợt thì ghi 3 dòng

Sau đó, user A muốn gia hạn cho toàn bộ đợt trên thì rất khó để xác định sách được mượn cùng đợt

Nhìn theo góc độ quan hệ

- Một quyển sách nằm trong nhiều phiếu mượn

- Một phiếu mượn chứa nhiều quyển sách

- Sách và phiếu mượn là quan hệ N - N

`SUY RA` 

Thiết kế DB ở trên sai vì nó đãng xử lí theo quna hệ 1 - 1. Một người mỗi lần chỉ mượn được 1 quyển 

`CẢI THIỆN THIẾT KẾ TRÊN`

Tách ra 2 bảng

- `LOAN`: lưu thông tin của mỗi lần mượn sách nhưng không lưu chi tiết từng quyển

- `LOANITEM`: lưu thông tin chi tiết từng quyển sách thuộc lần mượn nào

`📚 LOAN`
| Field | Type | Explain |
| ----- | ---- | ------- |
| id | UUIDv4 PRIMARY KEY | ID |
| reader_id | NOT NULL REFERENCES Reader(id) | Tham chiếu đến độc giả cụ thể |
| borrow_date  | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Thời gian mượn sách |
| due_date | TIMESTAMPTZ NOT NULL | Thời gian trả sách |
| return_date | TIMESTAMPTZ | Ngày trả sách thự tế |
| updated_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày cập nhật + múi giờ | 
| created_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày tạo + múi giờ | 

`📚 LOAN_ITEM`
| Field | Type | Explain |
| ----- | ---- | ------- |
| id | PRIMARY KEY(book_id, loan_id) | ID |
| book_id | NOT NULL REFERENCES Book(id) | Tham chiếu đến sách |
| loan_id | NOT NULL REFERENCES Loan(id) | Thuộc lần mượn nào |
| updated_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày cập nhật + múi giờ | 
| created_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày tạo + múi giờ | 

Nếu quy định của thư viện là sách mượn cùng đợt sẽ trả cùng lúc

Thì cột ***borrow_date***, ***due_date***, ***return_date*** năm ở table `LOAN`

Nếu tùy thuộc vào từng quyển sách thì 3 cột trên nên nằm ở table `LOAN_ITEM`


```sql
CREATE TABLE LOAN (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reader_id    UUID NOT NULL REFERENCES Reader(id),
    borrow_date  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    due_date     TIMESTAMPTZ NOT NULL,
    return_date  TIMESTAMPTZ,
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE LOAN_ITEM (
    book_id         UUID NOT NULL REFERENCES Book(id),
    loan_id         UUID NOT NULL REFERENCES Loan(id),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    PRIMARY KEY(book_id, loan_id)
);
```


