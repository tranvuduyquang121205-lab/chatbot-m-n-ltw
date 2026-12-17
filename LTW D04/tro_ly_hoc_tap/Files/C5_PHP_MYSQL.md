# Chương 5. Lập trình web với PHP và MySQL (buổi 7, 8, 9)

Đề cuối kỳ: 8/40 câu (4 mức 1, 2 mức 2, 2 mức 3). CLO1, CLO2. Đọc: Ebook chương 5; Duckett các chương về biểu mẫu, cookie, session và kết nối CSDL.
Thứ tự ở đây theo lịch buổi học: biểu mẫu → session, cookie → kết nối CSDL.

---
# Buổi 7: xử lý web form

## 5.1 Biểu mẫu
```html
<form action="xu-ly.php" method="post">
  Họ tên: <input type="text" name="ho_ten"><br>
  Mật khẩu: <input type="password" name="mat_khau"><br>
  Giới tính:
  <input type="radio" name="gioi_tinh" value="nam"> Nam
  <input type="radio" name="gioi_tinh" value="nu"> Nữ<br>
  Sở thích:
  <input type="checkbox" name="so_thich[]" value="doc"> Đọc
  <input type="checkbox" name="so_thich[]" value="code"> Code<br>
  Thành phố:
  <select name="tp"><option value="hcm">TP.HCM</option><option value="hn">Hà Nội</option></select><br>
  Ghi chú: <textarea name="ghi_chu"></textarea><br>
  <input type="submit" value="Gửi">
</form>
```
- `action`: tập tin server nhận dữ liệu. Bỏ trống hoặc không khai báo → gửi về **chính trang hiện tại**.
- `method`: không khai báo → **GET**.
- Khoá của `$_GET`/`$_POST` lấy từ thuộc tính **`name`**, giá trị từ dữ liệu nhập hoặc `value`.
- Radio cùng `name` để chỉ chọn được một. Checkbox đặt `name="x[]"` để PHP nhận **mảng**; không chọn gì thì khoá đó không tồn tại.

## 5.2 GET và POST
| | GET | POST |
|---|---|---|
| Dữ liệu nằm ở | URL (query string) | Phần thân (body) của request |
| Thấy trên thanh địa chỉ, lịch sử, log | Có | Không |
| Lưu bookmark | Được | Không |
| Dung lượng | Giới hạn theo độ dài URL | Lớn hơn nhiều |
| Dùng cho | Tìm kiếm, lọc, phân trang | Đăng nhập, đăng ký, thêm/sửa/xoá, tải tập tin |

`$_GET` và `$_POST` đều là **mảng kết hợp** siêu toàn cục. POST không hiện trên URL nhưng **chỉ an toàn khi dùng HTTPS**.
Query string: `search.php?q=ao&trang=2` cho `$_GET = ['q' => 'ao', 'trang' => '2']`. Ngăn các cặp bằng `&`.

## 5.3 Nhận và kiểm tra dữ liệu
```php
<?php
$loi = '';
$ten = trim($_POST['ho_ten'] ?? '');
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    if ($ten === '') {
        $loi = 'Bạn chưa nhập họ tên';
    } else {
        header('Location: chao.php?ten=' . urlencode($ten));
        exit;
    }
}
?>
<form method="post">
  <input type="text" name="ho_ten" value="<?= htmlspecialchars($ten) ?>">
  <button>Gửi</button>
</form>
<p><?= htmlspecialchars($loi) ?></p>
```
- Kiểm tra tồn tại: `isset($_GET['id'])`, hoặc `$_GET['id'] ?? ''`. Kiểm tra số: `is_numeric`.
- **Sticky form**: điền lại giá trị cũ vào `value`.
- **XSS**: mọi dữ liệu người dùng in ra HTML phải qua `htmlspecialchars()`.
- `header('Location: ...')` chuyển trang; phải gọi **trước khi in bất cứ gì**, và nên `exit` sau đó.
- Kiểm tra phía trình duyệt (`required`) chỉ để tiện; **server vẫn phải kiểm tra**.

---
# Buổi 8: session và cookie

HTTP **không lưu trạng thái**: mỗi request độc lập, nên cần session hoặc cookie để nhớ người dùng.

## 5.4 Session
Dữ liệu lưu **trên server**; trình duyệt chỉ giữ mã phiên (cookie `PHPSESSID`).
```php
<?php
session_start();                 // gọi ở đầu trang, trước mọi nội dung in ra
$_SESSION['user'] = 'an';
$_SESSION['cart'] = ['SP01' => 2];
unset($_SESSION['user']);        // xoá riêng một mục, giỏ hàng còn
session_destroy();               // huỷ cả phiên
```
`$_SESSION` là mảng. Phiên thường kết thúc khi đóng trình duyệt, khi gọi `session_destroy()` hoặc hết hạn trên server.

**Đối tượng Application** (tên trong đề cương) là khái niệm của ASP.NET: dữ liệu dùng chung cho mọi người dùng. PHP **không có** đối tượng này; dữ liệu dùng chung thường lưu trong CSDL, tập tin hoặc bộ nhớ đệm.

## 5.5 Cookie
Dữ liệu lưu **trên máy người dùng**, họ đọc và sửa được.
```php
<?php
setcookie('ngon_ngu', 'vi', time() + 86400 * 30, '/');  // tạo, sống 30 ngày
// Xoá: đặt hạn ở quá khứ
// setcookie('ngon_ngu', '', time() - 3600, '/');
echo $_COOKIE['ngon_ngu'] ?? 'chưa có';                 // giá trị mới có từ request SAU
```
`setcookie(tên, giá trị, hạn, đường dẫn, tên miền, secure, httponly)`. Hạn `0` hoặc bỏ trống: mất khi đóng trình duyệt. Phải gọi trước khi in nội dung.

| | Session | Cookie |
|---|---|---|
| Lưu ở | Server | Trình duyệt |
| Biến PHP | `$_SESSION` | `$_COOKIE` |
| An toàn | Cao hơn | Thấp hơn |
| Thời gian | Đến khi hết phiên | Theo hạn đặt |
| Ví dụ | Đăng nhập, quyền, giỏ hàng | Ngôn ngữ, giao diện |

**Không lưu mật khẩu trong cookie.** Đừng tin một cookie kiểu `user=admin` để cấp quyền vì người dùng sửa được.

## 5.6 Đăng nhập, bảo vệ trang, đăng xuất
Mật khẩu lưu bằng `password_hash()`, kiểm tra bằng `password_verify()`. (Ví dụ dùng `md5` trong một số tài liệu chỉ để minh hoạ, không an toàn.)
```php
<?php
// login.php (phần xử lý)
session_start();
$hash = password_hash('123456', PASSWORD_DEFAULT);  // thực tế: đọc từ CSDL
if (password_verify($_POST['mat_khau'] ?? '', $hash)) {
    session_regenerate_id(true);
    $_SESSION['user'] = 'an';
    header('Location: dashboard.php');
    exit;
}
header('Location: signin.php?error=1');
exit;
```
```php
<?php
// dashboard.php
session_start();
if (!isset($_SESSION['user'])) {
    header('Location: signin.php');
    exit;
}
echo 'Xin chào ' . htmlspecialchars($_SESSION['user']);
```
Đăng xuất: `session_start(); $_SESSION = []; session_destroy();` và xoá cookie ghi nhớ đăng nhập (nếu có).

---
# Buổi 9: kết nối PHP với MySQL

## 5.7 Kết nối
Cần 4 thông tin: **máy chủ, tài khoản, mật khẩu, tên CSDL**. Dùng thư viện **MySQLi**. Tách vào `config.php`, nạp bằng `require_once`.
Ví dụ dùng CSDL `qlsv` ở chương 4:
```php
<?php
// config.php
$conn = new mysqli('localhost', 'root', '', 'qlsv');
if ($conn->connect_error) {
    die('Kết nối thất bại');
}
$conn->set_charset('utf8mb4');   // lưu và hiện đúng tiếng Việt
```
Từ PHP 8.1, MySQLi mặc định ném ngoại lệ khi lỗi, nên có thể bọc `try { ... } catch (mysqli_sql_exception $e) { ... }`.
Kiểu thủ tục: `mysqli_connect(...)`, `mysqli_connect_error()`, `mysqli_query(...)`.

## 5.8 Đọc và ghi dữ liệu
```php
<?php
require_once 'config.php';
$result = $conn->query('SELECT ho_ten, diem FROM sinhvien ORDER BY diem DESC LIMIT 2');
foreach ($result->fetch_all(MYSQLI_ASSOC) as $row) {   // mỗi dòng: khoá là tên cột
    echo htmlspecialchars($row['ho_ten']), ': ', $row['diem'], "\n";
}
```
Quy trình: kết nối → thực thi SQL → lấy kết quả (`fetch_all`, `fetch_assoc`) → hiển thị → `$conn->close()`.

### Prepared statement
Nối dữ liệu người dùng vào câu SQL gây **SQL injection** (ví dụ nhập `' OR '1'='1`). Prepared statement gửi **khung câu lệnh** trước (dấu `?`), dữ liệu gửi sau nên không bao giờ bị hiểu là lệnh.
Ba bước: **prepare → bind_param → execute** (rồi lấy kết quả). Kiểu trong `bind_param`: `s` chuỗi, `i` số nguyên, `d` số thực, `b` nhị phân; số ký tự bằng số dấu `?`.
```php
<?php
require_once 'config.php';
$tu = '%' . ($_GET['q'] ?? 'Anh') . '%';
$min = 8.0;
$stmt = $conn->prepare('SELECT ho_ten FROM sinhvien WHERE ho_ten LIKE ? AND diem >= ?');
$stmt->bind_param('sd', $tu, $min);
$stmt->execute();
foreach ($stmt->get_result() as $row) {
    echo htmlspecialchars($row['ho_ten']), "\n";
}
```
```text
Lan Anh
```
Ngoài an toàn, prepared statement có lợi khi chạy **lặp lại nhiều lần** cùng một cấu trúc câu lệnh.

## 5.9 Tải tập tin lên
Form cần `method="post"` và `enctype="multipart/form-data"`; tập tin nằm trong `$_FILES`.
```php
<?php
$f = $_FILES['anh'] ?? null;
if ($f && $f['error'] === UPLOAD_ERR_OK) {
    $duoi = strtolower(pathinfo($f['name'], PATHINFO_EXTENSION));
    if (in_array($duoi, ['jpg', 'jpeg', 'png']) && getimagesize($f['tmp_name']) && $f['size'] <= 2_000_000) {
        move_uploaded_file($f['tmp_name'], 'uploads/' . bin2hex(random_bytes(8)) . '.' . $duoi);
    }
}
```
Luôn kiểm tra đuôi, nội dung, kích thước, và đặt tên mới. Thư mục `uploads/` phải tồn tại.

---
## Lỗi hay mắc
- `$_POST['x']` báo `Undefined array key` vì chưa kiểm tra.
- Sai `name` trong HTML so với khoá trong PHP.
- Quên `session_start()`; in ra nội dung trước `header`, `setcookie` (`headers already sent`).
- Nối chuỗi vào SQL; in dữ liệu người dùng không qua `htmlspecialchars`.
- Quên `set_charset` nên tiếng Việt thành `???`.

## Thực hành
- B7: form đổi chữ thành in hoa; máy tính 2 số (radio, báo lỗi chia 0); tìm kiếm bằng GET; đăng ký bằng POST có sticky form.
- B8: `page1.php` tạo session và cookie 5 phút, `page2.php` đọc; đăng nhập – trang bảo vệ – đăng xuất; giỏ hàng bằng session.
- B9: `config.php`, danh sách và tìm kiếm bằng `LIKE` + prepared statement; thêm mới có tải ảnh; phân trang bằng `LIMIT` và `?trang=`.

## Câu hỏi mang lên lớp
- Giỏ hàng nên lưu ở session, cookie hay CSDL trong từng trường hợp (khách chưa đăng nhập, đổi thiết bị)?
- AI viết cho bạn đoạn đăng nhập: bạn kiểm tra những gì trước khi nhận?
