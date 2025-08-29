Methods trong PHP là gì?

Method là một hàm (function) nhưng được định nghĩa bên trong một lớp (class).

Nó mô tả hành vi (behavior) của đối tượng.

Khi tạo một đối tượng từ class, bạn có thể gọi method để thực hiện một hành động nào đó.

 Đặc điểm chính của Method

Khai báo bên trong class (khác với function bình thường ở ngoài class).

Có thể nhận tham số và trả về giá trị.

Có các mức phạm vi truy cập (access modifiers):

public → có thể gọi từ mọi nơi.

private → chỉ gọi được bên trong class.

protected → chỉ gọi được trong class và các lớp kế thừa.

Có thể là static method (gọi mà không cần tạo đối tượng).

Phân loại Methods

Constructor: chạy tự động khi tạo đối tượng (__construct).

Destructor: chạy khi đối tượng bị hủy (__destruct).

Getter/Setter: dùng để lấy hoặc gán giá trị cho thuộc tính.

User-defined methods: do lập trình viên tự định nghĩa.

Magic methods (PHP có nhiều method đặc biệt như __toString(), __get(), __set(), __clone(), …).

 Ví dụ thực tế (chỉ mô tả, không code chi tiết)

Một class Car có method startEngine() để khởi động.

Một class Student có method getName() để lấy tên sinh viên.

Một class Math có static method add() để cộng hai số mà không cần tạo đối tượng.