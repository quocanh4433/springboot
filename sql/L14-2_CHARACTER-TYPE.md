## CHARACTER TYPE

| Data Type | Mức độ | Kích thước |
| --------- | ------ | ---------- |
| VARCHAR(n) | 🟢 `Quan trọng` | Tối đa n ký tự |
| TEXT | 🟢 `Quan trọng` | Biến đổi theo dữ liệu |
| CHAR(n) | ⚪ `Xem thêm` | Cố định n ký tự, nếu chuỗi ngắn hơn sẽ được đệm khoảng trắng bên phải. |

Trong PostgreSQL ``VARCHAR(n)`` và ``CHAR(n)`` khác nhau chủ yếu ở cách xử lý độ dài chuỗi.

> **Khuyến nghị:** Trong PostgreSQL, thông thường nên ưu tiên VARCHAR(n) hoặc TEXT. CHAR(n) ít được sử dụng vì việc đệm khoảng trắng thường không mang lại lợi ích đáng kể.

## Trường hợp thực tế

| Data Type | Trường hợp sử dụng | Tại sao chọn? |
| --------- | ------------------ | ------------- |
| VARCHAR(n) | Họ tên, email, số điện thoại | Giới hạn độ dài dữ liệu |
| TEXT | Nội dung bài viết, mô tả sản phẩm, bình luận | Không cần giới hạn độ dài theo nghiệp vụ |
| CHAR(n) | Mã quốc gia cố định 2 ký tự | Độ dài cố định |

Ví dụ: 

```sql
CREATE TABLE users (
    id              BIGSERIAL PRIMARY KEY,
    username        VARCHAR(50),
    email           VARCHAR(255),
    description     TEXT,
    country_code    CHAR(2)
);
```


	
		
		