# App Student Management
Quản lý thông tin khách hàng
- customer
- Subject
- Mark
# The 4th sprint task:
## User story 8: Model Database
Database: nơi lưu trữ dữ liệu

Model: là lớp (class) trong Laravel dùng để đại diện cho một bảng trong database và tương tác với bảng đó thông qua các phương thức của Eloquent.
``` php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Customer extends Model
{
    public $fillable = [
        'customerID',
        'customerName',
        'customerAddress',
    ];
}
```
## User story 9: ORM
Trong Laravel, ORM là Eloquent, giúp ánh xạ bảng trong database thành model và thao tác dữ liệu bằng code PHP thay vì SQL.
## code
1. Student Model
```
Class Customer extends Model {

}
```
1. Student table
```
php artisan make:migration create_Customer_table
```
2 methods:

- Up
```

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('customer', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
            $table->string('customerID');
            $table->string('customerName');
            $table->string('customerAddress');
        });
    }
```
- Down
```
 public function down(): void
    {
        Schema::dropIfExists('_customer');
    }
```
1. Cho dữ liệu vào DatabaseSeeder
![alt](https://github.com/dungnguyen05chtb-hue/myWedN09/blob/main/myFreedom/public/img/488614691-6c1f7f01-6068-4858-ad45-da151d73aeef.png)
## User story 10: CRUD
1. Định nghĩa CRUD là viết tắt của bốn thao tác cơ bản khi làm việc với cơ sở dữ liệu hoặc một hệ thống lưu trữ dữ liệu:

C – Create: Tạo mới (ví dụ: thêm bản ghi vào bảng, thêm người dùng mới).

R – Read: Đọc, truy vấn dữ liệu (ví dụ: lấy danh sách sinh viên từ bảng).

U – Update: Cập nhật, chỉnh sửa dữ liệu đã có (ví dụ: đổi tên sinh viên có id = 05 từ "Nam" thành "Minh").

D – Delete: Xóa dữ liệu (ví dụ: xóa sinh viên có ID = 5).
1. Code
Read CustomerController
```
class CustomerController extends Controller
{
    public function readCustomer()
    {
        $customer = Customer::All();
        return view('Customer', compact('customer'));
    }
}
```
Customer.blade.php
```<div>
  
@foreach($customer as $st)

<div class ="row">
<div class ="col"> {{$st -> customerName}}</div>
<div class ="col"> {{$st -> customerAddress}}</div>

</div>

@endforeach
</div>
```