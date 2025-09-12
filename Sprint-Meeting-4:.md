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
## User story 10: CRUD