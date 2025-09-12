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