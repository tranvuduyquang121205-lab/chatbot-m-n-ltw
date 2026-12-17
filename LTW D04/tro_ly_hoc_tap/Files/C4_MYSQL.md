# Chương 4. Hệ quản trị cơ sở dữ liệu MySQL (buổi 6)

Đề cuối kỳ: 6/40 câu (2 mức 1, 2 mức 2, 2 mức 3). CLO1, CLO2. Đọc: Ebook chương 4; Duckett chương về CSDL và SQL.

## Mục tiêu
- Mức 1: nhớ khái niệm bảng, cột, dòng, khoá, kiểu dữ liệu, công cụ phpMyAdmin.
- Mức 2: hiểu từng mệnh đề SQL làm gì.
- Mức 3: đọc câu truy vấn và suy ra kết quả; viết câu truy vấn cho yêu cầu.

## 4.1 Giới thiệu
MySQL là hệ quản trị CSDL **quan hệ**, mã nguồn mở, do Michael Widenius, Allan Larsson và David Axmark phát triển (1995), nay thuộc Oracle. XAMPP đi kèm **MariaDB**, dùng gần như giống MySQL trong phạm vi môn học.
- CSDL gồm nhiều **bảng**; bảng có **cột** (thuộc tính) và **dòng** (bản ghi).
- **PRIMARY KEY**: định danh duy nhất mỗi dòng, không trùng, không NULL; mỗi bảng chỉ một.
- **FOREIGN KEY**: trỏ tới khoá chính của bảng khác.
- Ràng buộc khác: `NOT NULL`, `UNIQUE`, `DEFAULT`, `AUTO_INCREMENT` (tự tăng).
- Kiểu dữ liệu: `INT`, `BIGINT`, `FLOAT`, `DOUBLE`, `DECIMAL(12,0)` (tiền), `VARCHAR(n)`, `TEXT`, `DATE`, `DATETIME`.

## 4.2 Tạo CSDL và bảng
Chạy lần lượt trong tab SQL của phpMyAdmin. Bộ dữ liệu này dùng cho mọi ví dụ bên dưới.
```sql
DROP DATABASE IF EXISTS qlsv;
CREATE DATABASE qlsv CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE qlsv;

CREATE TABLE lop (
  ma_lop VARCHAR(10) PRIMARY KEY,
  ten_lop VARCHAR(100) NOT NULL
);
CREATE TABLE sinhvien (
  id INT AUTO_INCREMENT PRIMARY KEY,
  ho_ten VARCHAR(100) NOT NULL,
  diem DECIMAL(4,1),
  ma_lop VARCHAR(10),
  FOREIGN KEY (ma_lop) REFERENCES lop(ma_lop)
);

INSERT INTO lop (ma_lop, ten_lop) VALUES
  ('HT01', 'Hệ thống 1'), ('HT02', 'Hệ thống 2'), ('HT03', 'Hệ thống 3');
INSERT INTO sinhvien (ho_ten, diem, ma_lop) VALUES
  ('Lan Anh', 8.5, 'HT01'), ('Minh', 6.0, 'HT02'), ('Anh Khoa', 7.0, 'HT01'),
  ('Vy', 9.0, 'HT02'), ('Phúc', 4.5, 'HT01'), ('Thảo', 7.5, NULL);
```
Tạo bảng chứa khoá chính (`lop`) **trước** bảng tham chiếu đến nó. Đổi cấu trúc: `ALTER TABLE ... ADD/DROP COLUMN`. Xoá: `DROP TABLE`, `DROP DATABASE` (không hoàn tác).

## 4.3 SELECT
Thứ tự viết bắt buộc:
`SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT`
(chỉ `SELECT` và `FROM` cần cho truy vấn bảng; phần còn lại tuỳ chọn).

- `WHERE`: `= <> > < >= <=`, `AND`, `OR`, `NOT`, `IN (...)`, `BETWEEN a AND b`, `LIKE`, `IS NULL`.
- `LIKE`: `%` thay chuỗi bất kỳ (kể cả rỗng), `_` thay đúng một ký tự. `'An%'` bắt đầu bằng An; `'%An%'` chứa An.
- `AND` ưu tiên hơn `OR`; dùng ngoặc khi trộn.
- `ORDER BY cot1 DESC, cot2`: mặc định `ASC`; cột sau chỉ xét khi cột trước bằng nhau.
- `LIMIT n`: n dòng đầu. `LIMIT a, b`: **bỏ qua a dòng, lấy b dòng** (phân trang).

```sql
SELECT ho_ten, diem FROM sinhvien WHERE ho_ten LIKE '%Anh%' ORDER BY diem DESC;
SELECT ho_ten FROM sinhvien ORDER BY diem DESC LIMIT 1, 2;
```
Kết quả: câu 1 cho Lan Anh, Anh Khoa. Câu 2 bỏ Vy, lấy Lan Anh, Thảo.

### Hàm tổng hợp, GROUP BY, HAVING
`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`. `WHERE` lọc **dòng trước khi gom**; `HAVING` lọc **nhóm sau khi gom**.
```sql
SELECT ma_lop, COUNT(*) AS so_sv, AVG(diem) AS tb
FROM sinhvien
WHERE diem >= 5
GROUP BY ma_lop
HAVING COUNT(*) >= 2;
```
Kết quả: HT01 (2 SV, tb 7.75), HT02 (2 SV, tb 7.5). Phúc bị `WHERE` loại trước; nhóm NULL chỉ 1 người nên bị `HAVING` loại.
Lưu ý: dùng cột thường cạnh hàm tổng hợp thì cột đó phải nằm trong `GROUP BY`.

### JOIN
| Loại | Lấy |
|---|---|
| `INNER JOIN` | Chỉ dòng khớp ở cả hai bảng |
| `LEFT JOIN` | Mọi dòng bảng trái; cột bảng phải là `NULL` nếu không khớp |
| `RIGHT JOIN` | Mọi dòng bảng phải; cột bảng trái là `NULL` nếu không khớp |

```sql
SELECT s.ho_ten, l.ten_lop FROM sinhvien AS s INNER JOIN lop AS l ON s.ma_lop = l.ma_lop;
SELECT s.ho_ten, l.ten_lop FROM sinhvien AS s LEFT JOIN lop AS l ON s.ma_lop = l.ma_lop;
SELECT s.ho_ten, l.ten_lop FROM sinhvien AS s RIGHT JOIN lop AS l ON s.ma_lop = l.ma_lop;
```
Số dòng lần lượt: 5, 6, 6. Thảo (không lớp) chỉ có ở `LEFT`; lớp HT03 (không SV) chỉ có ở `RIGHT`.
`AS` đặt tên tạm cho bảng hoặc cột để câu ngắn và rõ.

## 4.4 INSERT, UPDATE, DELETE
```sql
INSERT INTO sinhvien (ho_ten, ma_lop) VALUES ('Bảo', 'HT03');
UPDATE sinhvien SET diem = 8.0 WHERE ho_ten = 'Bảo';
DELETE FROM sinhvien WHERE ho_ten = 'Bảo';
```
- Nêu rõ danh sách cột khi `INSERT`; cột được phép NULL hoặc tự tăng có thể bỏ qua.
- **Thiếu `WHERE` thì UPDATE/DELETE tác động toàn bộ bảng.** Thử `SELECT` cùng điều kiện trước.
- `DELETE` xoá dòng, giữ bảng; `DROP TABLE` xoá cả bảng.

## 4.5 phpMyAdmin
Ứng dụng web viết bằng PHP để quản trị MySQL. XAMPP: nút **Admin** ở dòng MySQL, hoặc `http://localhost/phpmyadmin`. Mặc định: tài khoản `root`, mật khẩu trống (chỉ dùng trên máy học).
- **New** tạo CSDL (chọn `utf8mb4_unicode_ci` để lưu tiếng Việt).
- Tab **Structure** (cấu trúc), **Browse** (xem dữ liệu), **SQL** (chạy lệnh).
- **Export**: sao lưu ra tập tin `.sql`. **Import**: phục hồi từ `.sql`.

## Lỗi hay mắc
- Viết sai thứ tự mệnh đề; dùng `WHERE COUNT(*) > 2` thay vì `HAVING`.
- So sánh `= NULL` (phải là `IS NULL`).
- Nhầm `LIMIT a, b` thành "từ a đến b".
- Quên dấu nháy quanh chuỗi.

## Thực hành
- Cơ bản: tạo CSDL lớp – sinh viên có khoá, thêm 5 SV, `SELECT` có `WHERE`, `ORDER BY`, `INNER JOIN`.
- Nâng cao: thống kê theo nhóm với `GROUP BY`, `HAVING`; tìm dòng chưa từng xuất hiện ở bảng khác bằng `NOT IN` hoặc `LEFT JOIN ... IS NULL`.
- Thử thách: CSDL đồ án (`users`, `categories`, `products`, `orders`, `order_items`), dữ liệu mẫu, Export `database.sql`.

## Câu hỏi mang lên lớp
- Vì sao bảng `order_items` phải lưu giá tại thời điểm mua, dù bảng `products` đã có giá?
- Xoá một khách hàng đã có đơn hàng thì nên xử lý thế nào?
