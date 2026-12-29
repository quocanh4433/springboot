## THIẾT KẾ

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
| updated_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày cập nhật + múi giờ | 
| created_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày tạo + múi giờ | 

`📚 LOAN_ITEM`
| Field | Type | Explain |
| ----- | ---- | ------- |
| id | PRIMARY KEY(book_id, loan_id) | ID |
| book_id | NOT NULL REFERENCES Book(id) | Tham chiếu đến sách |
| loan_id | NOT NULL REFERENCES Loan(id) | Thuộc lần mượn nào |
| return_date | TIMESTAMPTZ | Ngày trả sách thự tế |
| is_return | BOOLEAN | Đã trả |
| updated_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày cập nhật + múi giờ | 
| created_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | Ngày tạo + múi giờ | 

Nếu quy định của thư viện là sách mượn cùng đợt sẽ trả cùng lúc

- cột ***borrow_date***, ***due_date*** ở table `LOAN`

- cột ***return_date*** ở table `LOAN_ITEM`. Do người mượn có thể không trả đủ sách trong cùng một đợt, lúc này mỗi sách sẽ lưu một thời gian trả khác nhau

Nếu tùy thuộc vào từng quyển sách thì 3 cột trên nên nằm ở table `LOAN_ITEM`


```sql
CREATE TABLE LOAN (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reader_id    UUID NOT NULL REFERENCES Reader(id),
    borrow_date  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    due_date     TIMESTAMPTZ NOT NULL,
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE LOAN_ITEM (
    book_id         UUID NOT NULL REFERENCES Book(id),
    loan_id         UUID NOT NULL REFERENCES Loan(id),
    return_date     TIMESTAMPTZ,
    is_return       BOOLEAN,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    PRIMARY KEY(book_id, loan_id)
);
```

## THỰC HÀNH

### `ĐỔ DỮ LIỆU VÀO BẢNG`
```sql
DELETE FROM BOOK CASCADE;
DELETE FROM READER CASCADE;
DELETE FROM LOAN CASCADE;
DELETE FROM LOAN_ITEM CASCADE;

CREATE TABLE BOOK (
    -- id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    -- id là uuidv4 nhưng dùng varchar để dễ thực hành
    id                VARCHAR(256) NOT NULL,
    name              VARCHAR(256) NOT NULL,
    author            VARCHAR(256),
    publication_year  SMALLINT,
    quantity          INT NOT NULL DEFAULT 0 CHECK (quantity >= 0),
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE READER (
    -- id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    -- id là uuidv4 nhưng dùng varchar để dễ thực hành
    id                VARCHAR(256) NOT NULL,
    name        VARCHAR(256) NOT NULL,
    phone       VARCHAR(20) NOT NULL,
    email       VARCHAR(100) NOT NULL UNIQUE,
    dateofbirth DATE,
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE LOAN (
    -- id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    -- id là uuidv4n nhưng dùng varchar để dễ thực hành
    id                VARCHAR(256) NOT NULL,
    reader_id    UUID NOT NULL REFERENCES Reader(id),
    borrow_date  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    due_date     TIMESTAMPTZ NOT NULL,
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE LOAN_ITEM (
    book_id         UUID NOT NULL REFERENCES Book(id),
    loan_id         UUID NOT NULL REFERENCES Loan(id),
    return_date     TIMESTAMPTZ,
    is_return       BOOLEAN,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY(book_id, loan_id)
);


INSERT INTO Reader (id, name, phone, email, dateofbirth) VALUES
  ('542de1f5-d1a3-416e-8b06-87a64e1ada30', 'Nguyễn Thị Mai', '0932658477', 'mai.nguyen@email.com', '2001-04-12'),
  ('e0c57af7-e616-447e-b45e-0f43c3a94969', 'Trần Văn Hùng', '035895415',  'hung.tran@email.com', '1998-09-30'),
  ('d8f50083-d7ee-4c0e-ae96-387516a91e6f', 'Lê Thu Hà', '0395485267', 'ha.le@email.com', '2003-01-25');

INSERT INTO Book (id ,name, author, publication_year, quantity) VALUES
  ('4a1ac324-0d64-40cd-a92a-43aef83bb175', 'Dế Mèn Phiêu Lưu Ký', 'Tô Hoài',         1941, 3),
  ('444fac95-8741-4f04-a42d-bc90cd4774a1', 'Số Đỏ', 'Vũ Trọng Phụng', 1936, 2),
  ('5ed60892-f15d-4952-8f9e-607825f55cd4', 'Nhà Giả Kim', 'Paulo Coelho', 1988, 5),
  ('f9cced55-1514-4db6-a4eb-8200ab3eabee', 'Tuổi Thơ Dữ Dội', 'Phùng Quán', 1988, 1);

INSERT INTO Loan (reader_id, borrow_date, due_date) VALUES
  ('542de1f5-d1a3-416e-8b06-87a64e1ada30', '2026-07-01', '2026-07-15'),
  ('e0c57af7-e616-447e-b45e-0f43c3a94969', '2026-07-03', '2026-07-17'),
  ('e0c57af7-e616-447e-b45e-0f43c3a94969', '2026-07-20', '2026-08-03');

INSERT INTO Loan_item (loan_id, book_id, is_return, return_date) VALUES
  ('d1400384-f661-46d6-9ddc-5ee6bbe051cc', '4a1ac324-0d64-40cd-a92a-43aef83bb175', TRUE,  '2026-07-10'),
  ('d1400384-f661-46d6-9ddc-5ee6bbe051cc', '5ed60892-f15d-4952-8f9e-607825f55cd4', FALSE, NULL),
  ('c84455f8-1a77-4a72-8b6b-2188cdbc7701', '444fac95-8741-4f04-a42d-bc90cd4774a1', FALSE, NULL),
  ('87d44988-8b74-45c4-a33f-46cea203a8a9', 'f9cced55-1514-4db6-a4eb-8200ab3eabee', FALSE, NULL);

SELECT (SELECT COUNT(*) FROM Reader)    AS doc_gia,
       (SELECT COUNT(*) FROM Book)      AS sach,
       (SELECT COUNT(*) FROM Loan)      AS phieu_muon,
       (SELECT COUNT(*) FROM Loan_item) AS chi_tiet;
```


### `TRẢ LỜI CÂU HỎI`

1. Danh sách những sách chưa được trả?

```sql
SELECT
    b.name,
    li.is_return
FROM Loan_item li
JOIN Book b ON b.id = li.book_id
WHERE li.is_return = FALSE
ORDER BY b.name;

-- Kết quả: Nhà Giả Kim, Số Đỏ, Tuổi Thơ Dữ Dội
```

2. Độc giả chưa thuê sách?

Từ bảng Reader nếu id không có trong bảng Loan thì độc gải chưa thuê sách

```sql
SELECT r.name
FROM reader r
LEFT JOIN loan l ON r.id = l.reader_id
WHERE l.id IS NULL
ORDER BY r.name;
```

3. Cho biết mỗi độc giả thuê bao nhiêu sách?

```sql
SELECT r.name, COUNT(li.book_id) AS so_luong_sach_thue
FROM reader r
LEFT JOIN loan l ON l.reader_id = r.id
LEFT JOIN loan_item li ON l.id = li.loan_id
GROUP BY r.id
ORDER BY so_luong_sach_thue
```