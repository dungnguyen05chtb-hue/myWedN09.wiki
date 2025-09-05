# Use Strong 5: Route
Điều khiển / định tuyến bộ điều khiển (Contreller) thực hiện gửi dữ liệu ( Model) ra bộ hiển thị (view)
# Use Strong 6: Controllers
Xử lí logic công việc giữa dữ liệu (Model) và giao diện (View)
## code:
**SinhvienController.php** 
Path: `App\Http\Controllers\SinhvienController`

php artisan make:controller SinhvienController

```bash
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class SinhvienController extends Controller
{
    public function hienthiSinhvien(){
        return view('', compact(''));
    }
}
```

# User Story 7: View
1. Khái niệm
View là phần giao diện người dùng — nơi hiển thị dữ liệu đã xử lý từ controller.
Trong Laravel, view được viết bằng Blade Template (có cú pháp mở rộng từ HTML + PHP).
1. Cấu trúc thư mục
/resources/views/ Ví dụ: resources/views/medical/index.blade.php
1. Hiển thị dữ liệu từ controller

Ví dụ controller:
```php
return view('medical.index', ['records' => $records]);
```
View nhận được biến $records và hiển thị: