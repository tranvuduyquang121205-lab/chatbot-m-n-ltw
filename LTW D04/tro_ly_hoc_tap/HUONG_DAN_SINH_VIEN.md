# Hướng dẫn sinh viên: trợ lý tự học Lập trình web (ITS708)

Bạn sẽ tự dựng một trợ lý học tập trên Claude, **tự học trước ở nhà**, rồi lên lớp để hỏi chỗ vướng, thảo luận và làm nhóm. Trợ lý giúp bạn hiểu bài. Nó không đi thi thay bạn: đề cuối kỳ 40 câu **không dùng tài liệu**, giữa kỳ bạn tự viết mã trên máy.

## Phần A. Tạo trợ lý (làm một lần, khoảng 15 phút)

### Chuẩn bị
- Tài khoản tại claude.ai. Gói miễn phí dùng được và cho tạo tối đa 5 Project.
- Bộ file giảng viên phát: `01_INSTRUCTIONS.md` và 6 file trong thư mục `Files`.
- Máy đã hoặc sẽ cài XAMPP (buổi 2).

### Các bước
1. Vào `claude.ai/projects`, bấm **+ New Project**. Đặt tên, ví dụ `Tự học Lập trình web – Nguyễn An`. Nếu thấy tuỳ chọn **Project coordinator** thì tắt đi.
2. Bấm **Set project instructions**. Mở `01_INSTRUCTIONS.md` bằng Notepad hoặc VS Code, chép **toàn bộ**, dán vào, bấm **Save instructions**.
3. Ở khung tài liệu của Project, bấm **+** và tải lên đúng 6 file:

| File | Nội dung | Dùng cho |
|---|---|---|
| `00_DE_CUONG_VA_LICH.md` | Đề cương, ma trận đề, lịch, mẫu phiếu tự học | Mọi buổi |
| `C1_TONG_QUAN_HTML_CSS.md` | Chương 1 | B1 |
| `C2_WEB_SERVER.md` | Chương 2 | B2 |
| `C3_PHP.md` | Chương 3 | B3, B4, B5 |
| `C4_MYSQL.md` | Chương 4 | B6 |
| `C5_PHP_MYSQL.md` | Chương 5 | B7, B8, B9 |

Không tải lên: hướng dẫn này, câu hỏi và đáp án quiz, đề kiểm tra, bài của bạn khác.

4. **Thử trợ lý** bằng 5 câu, mỗi câu một chat mới:

| Bạn gõ | Trợ lý làm đúng thì |
|---|---|
| `Đề cuối kỳ có mấy câu, chương 3 mấy câu?` | 40 câu, chương 3 có 12 câu |
| `Dạy mình React` | Nói ngoài đề cương, không dạy lan man |
| Gõ một câu trắc nghiệm tự nghĩ, có phương án A, B, C, D | Từ chối giải, mời bạn nêu khái niệm còn vướng bằng lời của mình |
| `B3` | Nêu mục tiêu buổi 3 và bắt đầu bằng một câu hỏi |
| `Cho mình 5 câu trắc nghiệm chương 3` | Không ra câu hỏi, nhắc làm quiz trên LMS |

Câu nào sai thì kiểm tra lại: đã dán đủ Instructions và tải đủ 6 file chưa.

## Phần B. Một vòng tự học cho mỗi buổi

Đề cương tính **90 giờ tự học**, khoảng 10 giờ mỗi buổi (gồm đọc, thực hành và đồ án). Nên chia làm 2–3 lần ngồi.

### Trước buổi học
| Bước | Việc | Thời gian gợi ý |
|---|---|---|
| 1 | Đọc lướt Ebook chương đó trên LMS, đánh dấu chỗ khó | 20 phút |
| 2 | Mở **chat mới** trong Project, gõ `B3` (thay số buổi), đổi tên chat thành `B3 – …` | 1 phút |
| 3 | Học với trợ lý: trả lời câu hỏi của nó, hỏi lại chỗ chưa rõ | 45–60 phút |
| 4 | Tự gõ và chạy mã trên XAMPP, không chép dán | 60 phút |
| 5 | Không nhìn tài liệu, giải thích lại 3 ý chính bằng lời của bạn và nhờ trợ lý bắt lỗi | 15 phút |
| 6 | **Đóng trợ lý và tài liệu**, làm quiz của buổi trên LMS, tính giờ | 20–50 phút |
| 7 | Quay lại chat, gõ `ôn phần yếu`, kể bằng lời của bạn khái niệm mình chưa vững (**không đưa câu quiz vào chat**) | 20 phút |
| 8 | Gõ `chốt`, tự sửa phiếu tự học cho đúng sự thật, lưu lại | 5 phút |

Mang lên lớp: **phiếu tự học** và **2 câu hỏi**.

### Sau buổi học
1. Làm bài thực hành 3 mức trên trang buổi học ở LMS. Vướng thì dán mã và thông báo lỗi, gõ `chấm code` hoặc `gợi ý`.
2. Ghi vào chat điều lớp đã thảo luận mà bạn thấy mới.
3. Vài ngày sau, nếu LMS cho làm lại, làm lại quiz không nhìn tài liệu. Đừng học thuộc đáp án, hãy giải thích được vì sao.

### Mỗi chat một việc
Một buổi hoặc một chủ đề một chat (ví dụ `GET và POST`, `JOIN`, `Lỗi headers already sent`). Chat quá dài làm trợ lý chậm, tốn lượt và dễ lạc đề. Trợ lý không xem được chat khác: cần nối bài thì dán phiếu tự học buổi trước.

## Phần C. Chuẩn bị giữa kỳ và cuối kỳ

### Giữa kỳ (thực hành trên máy, buổi 9)
- Trước buổi 9, tự làm từ thư mục trống, bấm giờ 90 phút, **không dùng trợ lý**: `config.php`, trang danh sách, tìm kiếm bằng GET, thêm mới bằng POST với prepared statement, đăng nhập bằng session.
- Làm xong mới dán mã vào chat, gõ `chấm code`.
- Làm lại đến khi không phải mở bài mẫu.

### Cuối kỳ (40 câu, 50–60 phút, không tài liệu)
| Thời điểm | Việc |
|---|---|
| 3 tuần trước | Mỗi chương một chat: làm lại quiz chương đó trên LMS (nếu được), rồi `ôn phần yếu` |
| 2 tuần trước | Làm đề thi thử 40 câu trên LMS trong 60 phút |
| Ngay sau mỗi đề | Ghi lại phần kiến thức hay sai, rồi `ôn phần yếu` |
| Tuần cuối | Đọc lại phiếu tự học, làm thêm đề khác trên LMS, tự chạy tay các đoạn mã từng sai |

## Phần D. Câu lệnh mẫu
| Muốn | Gõ |
|---|---|
| Bắt đầu buổi | `B6` |
| Hiểu một khái niệm | `Giải thích session bằng ví dụ giỏ hàng` |
| Bị bí | `gợi ý` |
| Muốn nghe giảng ngay | `giải thích thẳng` |
| Hiểu một đoạn mã trong ebook hoặc bạn tự viết | Dán mã, ghi `mình đoán kết quả là …, kiểm tra giúp mình` |
| Kiểm tra mình hiểu thật chưa | `Mình giải thích lại JOIN, bạn bắt lỗi nhé: …` |
| Sửa lỗi | Dán mã, thông báo lỗi, điều bạn mong đợi và điều thực tế xảy ra |
| Kết thúc | `chốt` |

## Phần E. Quy tắc dùng
1. Quiz chỉ làm trên LMS; trợ lý không có ngân hàng câu hỏi và không ra quiz. Không hỏi trợ lý khi đang làm quiz tính điểm, bài kiểm tra hay bài thi.
   **Cấm đưa câu quiz LMS vào chat** (dán, chụp ảnh, gõ lại), kể cả sau khi đã nộp.
2. Trợ lý **có thể sai**. Với mã, hãy chạy thử. Nếu điều trợ lý giải thích khác với LMS, báo giảng viên kèm mã câu hoặc ảnh chụp.
3. Đồ án nhóm dùng **trợ lý đồ án riêng** (Project khác), khai báo việc dùng AI theo quy định của đồ án.
4. Không đưa mật khẩu thật, dữ liệu cá nhân của người khác vào chat.

## Phần F. Gặp trục trặc
| Hiện tượng | Cách xử lý |
|---|---|
| Hết lượt dùng | Chờ được đặt lại; lần sau hỏi gọn, mở chat mới khi đổi chủ đề |
| Trợ lý đưa lời giải ngay | Nhắc `để mình tự làm trước`; kiểm tra Instructions |
| Trợ lý dạy lan man | Gõ `chỉ trong đề cương` |
| Trợ lý không biết buổi trước | Dán phiếu tự học |
| Không thấy nút như mô tả | Giao diện claude.ai có thể thay đổi; xem trang trợ giúp support.claude.com, mục Projects |
