# User Story 14: Resful API (Get)
## 1. Miêu tả 
RESTful API (GET) là HTTP GET phương pháp lấy dữ liệu Định dạng JSON hoặc XML . Các yêu cầu GET thường được lưu vào bộ nhớ đệm để cải thiện hiệu suất và có thể dễ dàng kiểm tra bằng trình duyệt hoặc các công cụ như Postman.
## 1. Code
```
public function bookStore(Request $request)
    {
        
        $book = Book::all();
        $data = json_decode($book, true);
        return response()->json($data);
    }
```
## 1. Demo 
# User Story 15: Rest (Post)
## 1. Miêu tả 
API RESTful là một điểm cuối API tuân theo các nguyên tắc REST và sử dụng phương thức HTTP POST để gửi dữ liệu đến máy chủ . Nó chủ yếu được sử dụng để tạo tài nguyên mới trên máy chủ, chẳng hạn như thêm bản ghi mới vào cơ sở dữ liệu. Dữ liệu được gửi trong phần thân yêu cầu , thường ở định dạng JSON , và máy chủ sẽ phản hồi bằng mã trạng thái để xác nhận thao tác.