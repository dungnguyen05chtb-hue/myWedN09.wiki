1. Cú pháp cơ bản của PHP
Mã PHP bắt đầu bằng `<?php` và kết thúc bằng `?>`.
Dấu chấm phẩy `;` dùng để kết thúc mỗi câu lệnh.
PHP không cần khai báo kiểu dữ liệu trước khi dùng biến.

2. Biến (Variables)
Bắt đầu bằng ký hiệu `$`, ví dụ: `$name = "An";`
Có thể lưu trữ các kiểu dữ liệu như: số, chuỗi, mảng, boolean,...
Tên biến phân biệt **chữ hoa và chữ thường**.

3. Hằng số (Constants)
Được khai báo bằng hàm `define()`, ví dụ: `define("SITE_NAME", "MyWebsite");`
Không thể thay đổi sau khi đã khai báo.
Dùng để kiểm tra điều kiện và xử lý tương ứng.
Cú pháp:

php
if ($age > 18) {
echo "Người lớn";
} else {
echo "Trẻ em";
}

5. Vòng lặp (for - while - foreach)

for: Lặp với số lần xác định.
while: Lặp khi điều kiện còn đúng.
foreach: Duyệt qua từng phần tử của mảng.