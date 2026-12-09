## SUBQUERY 

``Subquery`` là một câu query trong một câu query khác

Bạn có bảng **sinh_vien** và bảng **diem**, bạn biết được điểm của từng sinh viên bằng ``JOIN``.

Nhưng yêu cầu cần biết sinh viên nào trên điểm trung bình của tất cả sinh viên

Theo suy nghĩ thông thường bạn sẽ dùng 2 câu query

- Query 1 tính điểm trung bình trong bảng **diem**
```sql
SELECT ROUND(AVG(d.diem)) AS diem_tb
FROM diem d;

-- Giả sử kết quả là 7.75
-- Ghi nhớ kết quà này cho câu query tiếp theo
```

- Query 2 ghép 2 bảng và thêm WHERE với diem lớn hơn điêm trung binh vừa tính
```sql
SELECT sv.ho_ten, d.diem
FROM sinh_vien sv
INNER JOIN diem d ON sv.ma_sv = d.ma_sv
WHERE d.diem >= 7.75
ORDER BY d.diem;
```

``SUBQUERY`` lòng câu lệnh tính điểm trung bình vào câu lệnh bên dưới thành 1 câu query duy nhất


```sql
SELECT sv.ho_ten, d.diem
FROM sinh_vien sv
INNER JOIN diem d ON sv.ma_sv = d.ma_sv
WHERE d.diem >= (
    SELECT ROUND(AVG(d.diem))
    FROM diem
)
ORDER BY d.diem;
```

``LƯU Ý``

- không dùng dấu ``;`` bên trong subquery

- tránh trùng alias với bảng bên ngoài



## Vị trí SUBQUERY

1. Sau toán tử so sánh >, <, >=, <=, ...

    - Trả về 1 hàng * 1 cột
    
    - ⛔️Nếu trả về nhiều hơn 1 hàng - ERROR "more than one row returned" 

    ```sql
        SELECT ... FROM <bảng>
        WHERE <cột> > ( SELECT AVG(<cột>) FROM <bảng> );
    ```

    **Yêu cầu:**
    
    Sinh viên có điểm lớn hơn diểm trung bình của tất cả sinh viên

    ```sql
        SELECT sv.ho_ten, d.diem
        FROM sinh_vien sv
        INNER JOIN diem d ON sv.ma_sv = d.ma_sv
        WHERE d.diem >= (
            SELECT ROUND(AVG(d.diem))
            FROM diem
        )
        ORDER BY d.diem;
    ```


2. Sau IN/ NOT IN 

    - Trả về đúng 1 cột không giới hạn số hàng

    ```sql
        SELECT ... FROM <bảng A>
        WHERE <khóa> IN ( SELECT <khóa ngoại> FROM <bảng B> WHERE <điều kiện> );

        -- ⚠ hễ dùng NOT IN thì THÊM: AND <cột> IS NOT NULL vào truy vấn con
    ```

    **Yêu cầu:**

    Giả sử sinh viên ưu tú thỏa điều kiện:
        - học ở lớp học phần ``LHP01``
        - điểm của sinh viên đó ở lớp học phần ``LHP001`` >= 8

    Kiểm tra sinh viên ``SV001`` có thuộc nhóm sinh viên ưu tú

    ```sql
        SELECT sv.ho_ten, d.ma_lhp, d.diem
        FROM sinh_vien sv
        INNER JOIN diem d ON sv.ma_sv = d.ma_sv
        WHERE 'SV001' IN (
            SELECT diem.ma_sv
            FROM diem
            WHERE diem.diem >= 8 AND diem.ma_lhp = 'LHP01'
        );
    ```

    ```sql
        SELECT sv.ho_ten, d.ma_lhp, d.diem
        FROM sinh_vien sv
        INNER JOIN diem d ON sv.ma_sv = d.ma_sv
        WHERE 'SV001' NOT IN (
            SELECT diem.ma_sv
            FROM diem d
            WHERE diem.diem >= 8
                AND diem.ma_lhp = 'LHP01'
                AND diem.ma_sv IS NOT NULL
                -- ⚠ hễ dùng NOT IN thì THÊM: AND <cột> IS NOT NULL vào truy vấn con
        );
    ```

3. Sau FROM

    - Trả về nguyên 1 bảng đóng vai trò như bản nguồn

    ```sql
        -- ③ Sau FROM - trả về nguyên một BẢNG, luôn đặt alias cho nó
        SELECT ROUND(AVG(<tên_cột>), 2) FROM (
        SELECT <cột nhóm>, AVG(<cột>) AS <tên_cột> -- cột tính toán phải đặt tên
        FROM <bảng> GROUP BY <cột nhóm>
        ) AS <tên_bảng_tạm>; -- PostgreSQL 16+ cho bỏ,
        -- PG15 & MySQL thì bắt buộc
    ```

    **Yêu cầu:**

    Tính điểm trung bình của từng học phần và tính điểm trung bình của từng nhóm học phần

    ```sql
        SELECT ROUND(AVG(diem_tb_lhp), 2) AS diem_tb_tat_ca_lhp
        FROM (
            SELECT 
                d.ma_lhp, 
                ROUND(AVG(d.diem), 2) AS diem_tb_lhp
            FROM diem d
            GROUP BY d.ma_lhp
        ) AS bang_tam;
        -- PostgreSQL 16+ cho bỏ tên AS bang_tam,
        -- PG15 & MySQL thì bắt buộc phải có AS bang_tam
    ```

4. EXIST / NOT EXIST

    ```sql
        SELECT ... FROM <bảng A> a
        WHERE NOT EXISTS ( SELECT 1 FROM <bảng B> b WHERE b.<khóa ngoại> = a.<khóa> );
        -- SELECT 1 là cố ý: EXISTS không quan tâm hàng đó chứa gì
    ```

    **Yêu cầu:**

    Tìm sinh viên mà có từ 2 dòng điểm trơ lên

    ```sql
        SELECT sv.ma_sv, sv.ho_ten
        FROM sinh_vien sv
        WHERE EXIST (
            SELECT 1
            FROM diem d
            WHERE d.ma_sv = sv.ma_sv
            -- lưu ý có WHERE để lọc đúng dữ liệu
            GROUP BY d.ma_sv
            HAVING COUNT(*) >= 2
        );

    ```