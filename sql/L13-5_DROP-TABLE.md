
- **Phân biệt DELETE, TRUNCATE TABLE  và DROP TABLE**

1. ``DROP TABLE IF EXISTS cau_lac_bo;`` xóa toàn bộ bảng

2. ``DELETE:`` xóa từng dòng dữ liệu, có thể thêm điều kiện

3. ``TRUNCATE:`` dọn sạch dữ liệu trong bảng

Khác nhau giữa ``DELETE`` không điều kiện và ``TRUNCATE``? 

| Tiêu chí | DELETE không điều kiện | TRUNCATE |
| -------- | ---------------------- | -------- |
| Xóa toàn bộ dữ liệu |	Có | Có |
| Cơ chế |	Xóa từng dòng | Làm rỗng bảng |
| Tốc độ | Thường chậm hơn | Thường nhanh hơn |
| WHERE | Không sử dụng | Không hỗ trợ |
| DELETE Trigger |	Có kích hoạt | Không kích hoạt |
| TRUNCATE Trigger | Không kích hoạt | Có kích hoạt |
| Reset ID | Không | Có |
| Rollback | Có | Có |
| Foreign Key |	Có thể bị chặn | Có thể bị chặn |

