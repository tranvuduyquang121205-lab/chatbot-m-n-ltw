# Chương 2. Cài đặt và cấu hình web server (buổi 2)

Đề cuối kỳ: 6/40 câu (2 mức 1, 2 mức 2, 2 mức 3). CLO1. Đọc: Ebook chương 2 trên LMS.

## Mục tiêu
- Mức 1: nhớ tên phần mềm web server, thành phần của XAMPP/WAMP/MAMP, cổng mặc định, thư mục gốc, tên tập tin cấu hình.
- Mức 2: giải thích vì sao cần web server để chạy PHP.
- Mức 3: xử lý tình huống (xung đột cổng, không thấy lỗi, không truy cập được).

## 2.1 Giới thiệu web server
### Lịch sử
| Mốc | Sự kiện |
|---|---|
| 3/1989 | Tim Berners-Lee đề xuất hệ thống thông tin tại CERN (hoàn chỉnh đề xuất 11/1990) |
| 12/1990 | Trình duyệt và web server đầu tiên (CERN httpd, trên máy NeXT) |
| 1991 | Công bố World Wide Web ra cộng đồng |
| 1994 | Netscape phát hành phần mềm máy chủ thương mại |
| 1995 | Microsoft có IIS; Apache HTTP Server mã nguồn mở ra đời |
| Từ 2000 | Nginx, Lighttpd: xử lý nhiều kết nối đồng thời tốt hơn |
| Gần đây | Dịch vụ đám mây (AWS, Google Cloud, Azure) |

### Phần mềm web server theo ngôn ngữ
| Ngôn ngữ | Web server thường dùng |
|---|---|
| PHP | Apache, Nginx (cũng chạy được trên IIS, Lighttpd) |
| Java | Apache Tomcat, Jetty |
| ASP.NET | IIS |

**MySQL không phải web server**, đó là hệ quản trị cơ sở dữ liệu.

### Apache
Mã nguồn mở, miễn phí, phát hành 1995 (Apache Software Foundation), chạy trên Windows, Linux, macOS, cấu trúc **mô-đun** nên thêm chức năng được. Lưu lượng rất lớn có thể cân nhắc Nginx.

## 2.2 Cài đặt và cấu hình
### Bộ cài trọn gói
| Bộ | Gồm | Hệ điều hành |
|---|---|---|
| WAMP (WampServer) | Apache, MySQL/MariaDB, PHP | **Windows** |
| XAMPP | Apache, MariaDB, PHP, Perl, phpMyAdmin | Windows, Linux, macOS (đa nền tảng) |
| MAMP | Apache, MySQL, PHP | Tên gốc dành cho **Mac** (hãng nay có cả bản Windows) |
| LAMP | Linux, Apache, MySQL, PHP | **Linux** |

Vì sao dùng: tạo máy chủ cục bộ (localhost) trên máy cá nhân để lập trình và kiểm thử, không phải cài và ghép từng phần mềm.

### Cài XAMPP
1. Tải tại apachefriends.org, chọn bản đúng hệ điều hành, PHP 8.1 trở lên.
2. Chọn ít nhất Apache, MySQL, PHP, phpMyAdmin.
3. Mở **XAMPP Control Panel**, bấm Start cho **Apache** và **MySQL** đến khi có nền xanh.
4. Mở `http://localhost/` để kiểm tra.

### Chạy trang PHP đầu tiên
Thư mục gốc: XAMPP `C:\xampp\htdocs\`; WAMP `C:\wamp64\www\`.
Tạo `htdocs\my_site\index.php`:
```php
<?php
echo "Lập trình web";
```
```text
Lập trình web
```
Truy cập `http://localhost/my_site/`. **Không** nhấp đúp mở tập tin: khi đó trình duyệt dùng `file://`, không có web server nên PHP không chạy.

Khi URL chỉ ghi tên thư mục, Apache tìm tập tin mặc định (`index.php`, `index.html`). Không có thì hiện danh sách tập tin hoặc báo 403, tuỳ cấu hình.

### Cấu hình Apache: `httpd.conf`
Mở từ Control Panel: nút Config của Apache → `httpd.conf`.
- Đổi cổng khi cổng 80 bị chiếm (IIS, phần mềm khác):
```text
Listen 8080
ServerName localhost:8080
```
Restart Apache rồi vào `http://localhost:8080/`.
- Vào sai cổng so với cổng server đang nghe thì trình duyệt không kết nối được.
- `LimitRequestBody` giới hạn kích thước yêu cầu tải lên (byte); `LoadModule rewrite_module ...` bật URL thân thiện.
- Máy đã chạy IIS mà cài thêm Apache: cho một trong hai dùng cổng khác.

### Cấu hình PHP: `php.ini`
| Tham số | Ý nghĩa |
|---|---|
| `display_errors` | `On` khi phát triển để thấy lỗi; `Off` khi chạy thật để không lộ thông tin |
| `upload_max_filesize`, `post_max_size` | Giới hạn tải tập tin, dữ liệu gửi lên |
| `memory_limit` | Bộ nhớ tối đa cho một tập lệnh |
| `max_execution_time` | Thời gian chạy tối đa (giây) |

Sửa `httpd.conf` hay `php.ini` xong đều phải **restart Apache**. Cấu hình MySQL nằm ở `my.ini`. Mẹo nhớ: đổi cổng web → `httpd.conf`; đổi cách PHP chạy → `php.ini`.

## Xử lý sự cố
| Triệu chứng | Kiểm tra |
|---|---|
| Apache không xanh | Cổng 80/443 bị chiếm: đổi cổng; xem Logs |
| Trình duyệt hiện mã PHP | Đang mở bằng `file://`, hoặc đuôi tập tin không phải `.php` |
| 404 | Sai tên thư mục, tên tập tin, hoặc đặt ngoài thư mục gốc |
| Trang trắng | Bật `display_errors`, xem log lỗi |
| Máy bạn khác không vào được `localhost` của mình | `localhost` (127.0.0.1) luôn là chính máy đang gõ. Muốn người khác vào qua Internet cần hosting hoặc công cụ đường hầm |

## Thực hành (3 mức)
- Cơ bản: cài XAMPP, chạy `ltweb.php` in "Lập trình web PHP", chụp màn hình.
- Nâng cao: đổi Apache sang cổng 8080, bật `display_errors`, đưa trang buổi 1 vào `htdocs`, tách CSS.
- Thử thách: tách trang cửa hàng thành `config.php`, `includes/header.php`, `includes/footer.php`, `index.php`; đưa lên Internet cho đồ án.

## Câu hỏi mang lên lớp
- Cửa hàng chạy được ở `localhost`: còn thiếu những gì để khách ngoài Internet mua được?
- Vì sao máy chủ thật phải tắt `display_errors`?
