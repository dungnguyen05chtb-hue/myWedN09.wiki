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
