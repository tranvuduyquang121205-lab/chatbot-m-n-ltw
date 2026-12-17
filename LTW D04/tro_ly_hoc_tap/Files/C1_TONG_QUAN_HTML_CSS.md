# Chương 1. Tổng quan lập trình web, HTML và CSS (buổi 1)

Đề cuối kỳ: 8/40 câu (4 mức 1, 4 mức 2). CLO1. Đọc: Ebook chương 1 trên LMS; Duckett phần mở đầu và chương 1.

## Mục tiêu
- Mức 1: nêu được client, server, HTTP, URL, hosting, web tĩnh/động, front-end/back-end, thẻ HTML và cách dùng CSS.
- Mức 2: giải thích được chuyện gì xảy ra từ lúc gõ địa chỉ đến khi trang hiện ra; phân biệt đúng/sai các phát biểu.
- Thực hành: tự viết một trang HTML có CSS.

## 1.1 Mô hình hoạt động của website
Website chạy theo mô hình **client – server**:
1. Người dùng gõ URL hoặc bấm liên kết.
2. **Web client** (thường là trình duyệt: Chrome, Edge, Firefox, Safari; cũng có thể là ứng dụng điện thoại) gửi **HTTP request**.
3. **Web server** tìm hoặc xử lý tài nguyên (có thể truy vấn cơ sở dữ liệu).
4. Web server trả **HTTP response**; trình duyệt hiển thị.

- **Web server** vừa chỉ máy tính, vừa chỉ phần mềm chạy trên máy đó (Apache, Nginx, IIS). Một web server phục vụ được nhiều người cùng lúc và có thể chứa nhiều website. Dữ liệu của website không bắt buộc nằm trên chính máy đó (cơ sở dữ liệu, ảnh có thể đặt ở máy khác).
- **HTTP** (HyperText Transfer Protocol): bộ quy tắc trao đổi tài liệu trên web. **HTTPS** là HTTP có mã hoá. Cổng mặc định: HTTP 80, HTTPS 443.
- Mã trạng thái hay gặp: 200 thành công; 301/302 chuyển hướng; 403 bị cấm; 404 không tìm thấy tài nguyên; 500 lỗi phía máy chủ.

### URL (Uniform Resource Locator)
```text
https://shop.vn:8080/san-pham/chi-tiet.php?id=12&mau=do#danh-gia
scheme   host   port        path                 query     fragment
```
- **host**: máy chủ chứa tài nguyên. **port**: bỏ trống thì dùng cổng mặc định.
- **query string** bắt đầu sau `?`, gồm các cặp `khóa=giá trị`, nối nhau bằng `&`. Dùng để gửi tham số lên server.

### Web hosting
Dịch vụ cho thuê không gian máy chủ để website truy cập được qua Internet, thường kèm bảo mật, sao lưu, hỗ trợ kỹ thuật.
| Loại | Đặc điểm | Hợp với |
|---|---|---|
| Shared | Nhiều website dùng chung một máy chủ | Web nhỏ, chi phí thấp |
| VPS | Máy vật lý chia thành nhiều máy ảo độc lập | Cần tuỳ biến, lưu lượng vừa |
| Dedicated | Cả máy vật lý cho một khách hàng | Web lớn |
| Cloud | Nhiều máy chủ, tăng giảm tài nguyên linh hoạt | Tải thay đổi nhiều |

## 1.2 Web tĩnh và web động
| | Web tĩnh | Web động |
|---|---|---|
| Nội dung | Giống nhau với mọi người dùng | Thay đổi theo người dùng, thời điểm |
| Công nghệ | HTML, CSS, có thể có JavaScript | Thêm ngôn ngữ back-end (PHP…) và CSDL |
| Server | Gửi thẳng tập tin | Chạy mã rồi mới trả HTML |
| Chi phí | Thấp | Cao hơn, cần chuyên môn |

Web tĩnh vẫn có thể có hiệu ứng JavaScript. "Động" là nói về nội dung được tạo ra, không phải hình ảnh chuyển động.
Với tập tin `.php`: web server gọi bộ xử lý PHP, PHP chạy mã, trả kết quả (HTML) cho trình duyệt. Trình duyệt **không bao giờ nhận mã PHP**.

- **Front-end**: phần người dùng thấy và tương tác, chạy trên trình duyệt (HTML, CSS, JavaScript).
- **Back-end**: xử lý yêu cầu và dữ liệu trên server (PHP, Python, Java, C#…; MySQL).

## 1.3 HTML
HTML (HyperText Markup Language) là ngôn ngữ **đánh dấu** để dựng cấu trúc nội dung, do Tim Berners-Lee công bố năm 1991; phiên bản hiện hành là HTML5. HTML không phải ngôn ngữ lập trình.

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <title>Cửa hàng của tôi</title>
  <link rel="stylesheet" href="assets/style.css">
</head>
<body>
  <h1>Cửa hàng của tôi</h1>
  <p>Chào mừng bạn.</p>
  <ul>
    <li><a href="san-pham.html">Sản phẩm</a></li>
  </ul>
  <img src="images/ao.jpg" alt="Áo thun" width="200">
  <table>
    <tr><th>Tên</th><th>Giá</th></tr>
    <tr><td>Áo thun</td><td>150.000</td></tr>
  </table>
</body>
</html>
```
| Thẻ | Công dụng |
|---|---|
| `<h1>`…`<h6>`, `<p>` | Tiêu đề, đoạn văn |
| `<a href>` | Liên kết (`target="_blank"` mở tab mới) |
| `<img src alt>` | Ảnh |
| `<ul>`, `<ol>`, `<li>` | Danh sách không số, có số |
| `<table>`, `<tr>`, `<th>`, `<td>` | Bảng, dòng, ô tiêu đề, ô dữ liệu |
| `<div>`, `<span>` | Khối, đoạn trong dòng |
| `<form>`, `<input>` | Biểu mẫu (học kỹ ở chương 5) |

## 1.4 CSS
CSS (Cascading Style Sheets) quyết định cách trình bày. Cú pháp: `bộ-chọn { thuộc-tính: giá-trị; }`.

| Cách dùng | Đặt ở đâu | Khi nào |
|---|---|---|
| Inline | `style="..."` ngay trong thẻ | Chỉnh nhanh một phần tử |
| Internal | `<style>` trong `<head>` | Một trang riêng |
| External | Tập tin `.css`, gắn bằng `<link>` | Dự án thật: dùng chung, dễ bảo trì |

Bộ chọn: theo thẻ `p`, theo lớp `.gia` (nhiều phần tử dùng chung), theo định danh `#dau-trang` (duy nhất). Khi xung đột: inline > `#id` > `.class` > thẻ; cùng mức thì khai báo sau thắng.
**Box model**, từ trong ra: nội dung → `padding` → `border` → `margin`.
Thuộc tính hay dùng: `color`, `background-color`, `font-size`, `font-weight`, `text-align`, `text-decoration`, `line-height`, `width`, `height`, `margin`, `padding`, `border`, `display`.
Thư viện CSS: **Bootstrap**, **Tailwind CSS** cung cấp sẵn lớp và thành phần giao diện.

## Lỗi hay mắc
- Quên `<meta charset="UTF-8">` làm hỏng tiếng Việt.
- Nhầm HTML với ngôn ngữ lập trình; nhầm front-end với "web tĩnh".
- Dùng `#id` cho nhiều phần tử.
- Đường dẫn ảnh, CSS sai thư mục hoặc sai chữ hoa/thường.

## Thực hành (3 mức)
- Cơ bản: `index.html` giới thiệu bản thân: tiêu đề, đoạn văn, ảnh, danh sách, bảng, liên kết.
- Nâng cao: thêm bảng thời khoá biểu và biểu mẫu liên hệ; chuyển CSS sang tập tin riêng.
- Thử thách: phác trang chủ cửa hàng (đầu trang, menu, banner, lưới 6 sản phẩm, chân trang).

## Câu hỏi mang lên lớp
- Trang chủ của một sàn TMĐT có phần nào có thể làm tĩnh, phần nào phải động?
- AI viết được HTML trong vài giây, vậy người lập trình web còn phải hiểu gì?
