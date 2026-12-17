# Chương 3. Ngôn ngữ lập trình PHP (buổi 3, 4, 5)

Đề cuối kỳ: **12/40 câu** (4 mức 1, 4 mức 2, 4 mức 3), chương nhiều câu nhất. CLO1, CLO2. Đọc: Ebook chương 3; Duckett các chương về PHP cơ bản (biến, toán tử, rẽ nhánh, vòng lặp, mảng, hàm).

Mục tiêu chung: đọc đoạn mã và **tự tính ra kết quả trên giấy**, rồi mới chạy kiểm tra.

---
# Buổi 3

## 3.1 Giới thiệu
- PHP do **Rasmus Lerdorf** phát triển, công bố năm **1995**. Là ngôn ngữ kịch bản chạy **phía server**, cú pháp gần với **C và Perl**.
- Ưu điểm: mã nguồn mở, miễn phí, dễ học, kết nối nhiều CSDL (MySQL, SQL Server, Oracle, PostgreSQL), nhiều thư viện, chạy trên nhiều hệ điều hành và web server.
- Nhược điểm: khó bảo vệ mã nguồn khi bàn giao; chủ yếu dành cho web.

## 3.2 Cú pháp cơ bản
- Tập tin đuôi `.php`; mã đặt trong `<?php ... ?>`; một tập tin có thể chứa cả HTML, CSS, JavaScript.
- Mỗi câu lệnh kết thúc bằng `;`.
- Xuất dữ liệu: `echo` hoặc `print`. Viết tắt `<?= $x ?>` tương đương `<?php echo $x; ?>`.
- Chú thích: `//` hoặc `#` (một dòng), `/* ... */` (nhiều dòng).

## 3.3 Biến và hằng
- Biến bắt đầu bằng `$`, tiếp theo là chữ cái hoặc `_`, sau đó chữ, số, `_`. Không có dấu `-`, không bắt đầu bằng số.
- Tên biến **phân biệt hoa thường**: `$gia` khác `$Gia`.
- Không cần khai báo kiểu; kiểu theo giá trị được gán.
- Hằng: `define('THUE', 0.1);` hoặc `const PHI_SHIP = 30000;`. Không có `$`, không gán lại được.

## 3.4 Kiểu dữ liệu
Tám kiểu: **String, Integer, Float (double), Boolean, Array, Object, NULL, Resource**. PHP không có kiểu `Single` hay `Char`.
- `var_dump($x)` in kiểu và giá trị (dùng khi gỡ lỗi).
- Số nguyên: phạm vi phụ thuộc máy, xem `PHP_INT_MAX` (PHP 64 bit lớn hơn nhiều so với mốc 32 bit ±2.147.483.647 ghi trong một số tài liệu).
- Chuỗi: nháy kép **thay biến bằng giá trị**, nháy đơn **in nguyên văn**.

```php
<?php
$sp = "Áo";
echo "Mua $sp\n";
echo 'Mua $sp' . "\n";
echo 'Mua ' . $sp . "\n";
var_dump(5 . 8, "6" * 4);
```
```text
Mua Áo
Mua $sp
Mua Áo
string(2) "58"
int(24)
```
`.` là **nối chuỗi**, `.=` là nối rồi gán lại. `*`, `+` với chuỗi số thì tính như số.

### Ép kiểu
| Ép sang | Quy tắc |
|---|---|
| `(string)` | `true` → `"1"`; `false`, `null` → `""` |
| `(int)` | cắt phần thập phân; `"25 kg"` → 25; `"abc"` → 0 |
| `(bool)` | thành `false`: `0`, `0.0`, `""`, `"0"`, mảng rỗng, `null`. Còn lại là `true`, kể cả số âm |
| `(array)` | giá trị đơn → mảng một phần tử |

## 3.5 Toán tử và biểu thức
Biểu thức là sự kết hợp giá trị, biến, toán tử, hàm để cho ra một giá trị.
- Số học: `+ - * / %` (chia lấy dư) `**` (luỹ thừa). Gán: `= += -= *= /= %=`.
- So sánh: `==` bằng giá trị; `===` bằng **cả giá trị lẫn kiểu**; `!=` hoặc `<>`; `!==`; `< > <= >=`.
- Logic: `&&`, `||`, `!`, `and`, `or`, `xor`.
- Điều kiện gọn: `đk ? a : b`; `$x ?? 'mặc định'` (dùng vế phải khi `$x` chưa có hoặc `null`).
- Tăng/giảm: `++$x` tăng **rồi** trả giá trị mới; `$x++` trả giá trị **cũ** rồi mới tăng. `--` tương tự.

```php
<?php
$a = 3;
$kq = $a++ * 2 + ++$a;
echo "$kq $a\n";
var_dump("7" == 7, "7" === 7, 0 == "abc");
$x = true and false;
var_dump($x);
```
```text
11 5
bool(true)
bool(false)
bool(false)
bool(true)
```
Giải thích: `$a++` cho 3 (a thành 4), 3×2 = 6; `++$a` cho 5; tổng 11. `0 == "abc"` là `false` từ PHP 8. `$x = true and false` gán `true` cho `$x` trước vì `=` ưu tiên hơn `and`.
Khi viết mã thật, đừng đổi một biến nhiều lần trong cùng một biểu thức; dạng này chỉ để luyện đọc mã.

### Độ ưu tiên (cao → thấp, PHP 8)
`**` → `++ -- (ép kiểu)` → `!` → `* / %` → `+ -` → `.` → `< <= > >=` → `== != === !==` → `&&` → `||` → `??` → `?:` → `= += -=…` → `and` → `xor` → `or`.
Từ PHP 8, `.` thấp hơn `+ -`. Ngoặc `( )` luôn thắng, khi phân vân hãy thêm ngoặc.

```php
<?php
echo 4 + 2 * 3 ** 2, "\n";
echo "Tổng: " . 2 + 3, "\n";
```
```text
22
Tổng: 5
```

## 3.6 Điều kiện và rẽ nhánh
```php
<?php
$tong = 850000;
if ($tong >= 1000000) {
    $giam = 0.10;
} elseif ($tong >= 500000) {
    $giam = 0.05;
} else {
    $giam = 0;
}
echo $tong * (1 - $giam), "\n";

$thang = 4;
switch ($thang) {
    case 2:
        echo "28 hoặc 29 ngày\n";
        break;
    case 4: case 6: case 9: case 11:
        echo "30 ngày\n";
        break;
    default:
        echo "31 ngày\n";
}
```
```text
807500
30 ngày
```
`switch` so sánh kiểu `==`; thiếu `break` thì chạy tiếp xuống case sau.

---
# Buổi 4

## 3.7 Vòng lặp
| Vòng lặp | Kiểm tra điều kiện | Dùng khi |
|---|---|---|
| `while` | trước | chưa biết số lần |
| `do ... while` | **sau**, chạy ít nhất 1 lần | cần chạy rồi mới xét |
| `for` | trước | biết số lần |
| `foreach` | theo phần tử | duyệt mảng |

`break` thoát hẳn vòng lặp; `continue` bỏ phần còn lại của lần này, sang lần kế. Quên thay đổi biến điều kiện gây **lặp vô hạn**.

```php
<?php
for ($i = 1; $i <= 6; $i++) {
    if ($i == 2) continue;
    if ($i == 5) break;
    echo $i;
}
echo "\n";
$n = 9;
do {
    echo "chạy với n=$n\n";
    $n++;
} while ($n < 5);
```
```text
134
chạy với n=9
```

## 3.8 Mảng
| Loại | Ví dụ |
|---|---|
| Chỉ số (từ 0) | `$mau = ['đỏ', 'xanh']; // $mau[1] là 'xanh'` |
| Kết hợp | `$gia = ['ao' => 150000, 'quan' => 350000]; // $gia['ao']` |
| Đa chiều | `$gio[0]['ten']` |

Thêm phần tử: `$mau[] = 'vàng';`. Đếm: `count($mau)`.

```php
<?php
$gio = [
    ['ten' => 'Áo', 'gia' => 150000, 'sl' => 2],
    ['ten' => 'Nón', 'gia' => 80000, 'sl' => 0],
];
$tong = 0;
foreach ($gio as $i => $sp) {
    $tong += $sp['gia'] * $sp['sl'];
    echo $i + 1, ". ", $sp['ten'], $sp['sl'] == 0 ? " (hết)" : "", "\n";
}
echo number_format($tong, 0, ',', '.'), "đ\n";
```
```text
1. Áo
2. Nón (hết)
300.000đ
```
`foreach ($m as $v)` lấy giá trị; `foreach ($m as $k => $v)` lấy cả khoá.

---
# Buổi 5

## 3.9 Hàm
- Định nghĩa `function ten($tham_so, $mac_dinh = 1) { ... return ...; }`; gọi `ten(5);`.
- **Tham số** ở định nghĩa, **đối số** là giá trị truyền khi gọi. Tham số có mặc định đặt sau.
- Mặc định truyền **theo giá trị** (hàm làm việc trên bản sao). Thêm `&` để truyền **tham chiếu** (sửa được biến gốc).
- Biến trong hàm là cục bộ.
- Hàm **đệ quy** tự gọi lại chính nó, phải có điều kiện dừng.

```php
<?php
function tang(int $x) { $x += 10; }
function tangThat(int &$x) { $x += 10; }
function thanhTien($gia, $sl = 1) { return $gia * $sl; }
function tongDen($n) { return $n <= 0 ? 0 : $n + tongDen($n - 1); }

$v = 5;
tang($v);      echo $v, "\n";
tangThat($v);  echo $v, "\n";
echo thanhTien(20000), " ", thanhTien(20000, 3), "\n";
echo tongDen(4), "\n";
```
```text
5
15
20000 60000
10
```

## 3.10 Hàm dựng sẵn hay dùng
| Nhóm | Hàm |
|---|---|
| Số | `abs`, `round($x, 1)`, `number_format($x, 0, ',', '.')` |
| Ngày giờ | `date('d/m/Y')`, `date('H:i:s')` |
| Chuỗi | `strlen` (đếm byte; tiếng Việt dùng `mb_strlen`), `substr`, `strtolower`, `strtoupper`, `mb_strtoupper`, `str_replace`, `explode` (chuỗi → mảng), `implode` (mảng → chuỗi) |
| Mảng, biến | `count`, `is_array`, `in_array` (tìm **giá trị**), `array_key_exists` (tìm **khoá**), `isset`, `empty`, `unset`, `print_r`, `var_dump` |

| Hàm sắp xếp | Sắp theo | Giữ khoá? |
|---|---|---|
| `sort` / `rsort` | giá trị tăng / giảm | **Không**, đánh số lại từ 0 |
| `asort` / `arsort` | giá trị tăng / giảm | Có |
| `ksort` / `krsort` | khoá tăng / giảm | Có |

```php
<?php
$d = ['b' => 7, 'a' => 9, 'c' => 4];
$x = $d; sort($x);  echo implode(',', array_keys($x)), " | ", implode(',', $x), "\n";
$y = $d; asort($y); echo implode(',', array_keys($y)), " | ", implode(',', $y), "\n";
$z = $d; ksort($z); echo implode(',', array_keys($z)), " | ", implode(',', $z), "\n";
unset($d['a']);
print_r($d);
print_r(explode('@', 'an@hub.edu.vn'));
```
```text
0,1,2 | 4,7,9
c,b,a | 4,7,9
a,b,c | 9,7,4
Array
(
    [b] => 7
    [c] => 4
)
Array
(
    [0] => an
    [1] => hub.edu.vn
)
```

## 3.11 Tách mã ra nhiều tập tin
| Lệnh | Tập tin không tồn tại | Chèn lặp lại |
|---|---|---|
| `include` | Cảnh báo, **chạy tiếp** | Có |
| `require` | Lỗi nghiêm trọng, **dừng** | Có |
| `include_once` | Cảnh báo, chạy tiếp | Chỉ một lần |
| `require_once` | Lỗi, dừng | Chỉ một lần |

Cấu hình, thư viện hàm: dùng `require_once`. Đầu trang, chân trang: `include` hoặc `require`.

---
## Lỗi hay mắc
- Nhầm `=` với `==`, `==` với `===`.
- Dùng nháy đơn rồi chờ biến được thay.
- Quên `;`, quên `$`, sai hoa/thường tên biến.
- Truy cập khoá không tồn tại (`Undefined array key`): kiểm tra bằng `isset`.
- Dùng `sort` cho mảng kết hợp rồi mất khoá.

## Thực hành
- B3: số lớn nhất trong 3 số; số ngày của tháng bằng `switch`; đổi số tiền ra các mệnh giá; hoá đơn có giảm giá bậc thang và phí ship.
- B4: max, min, tổng, số chẵn của mảng 10 số; bảng cửu chương thành bảng HTML; lưới sản phẩm từ mảng đa chiều.
- B5: `giai_thua($n)`, `trung_binh($mang)`, `hoan_vi(&$a, &$b)`; tách email bằng `explode`; `includes/helpers.php` cho đồ án.

## Câu hỏi mang lên lớp
- Khi nào `==` gây lỗi nghiệp vụ trong cửa hàng (mã giảm giá, số lượng tồn)?
- Phần nào của cửa hàng nên gói thành hàm trước tiên, vì sao?
