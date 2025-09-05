# Spring meeting 3
## User story 4: Route
Các khái niệm thường gặp “liên quan đến route”

Route Parameter: biến nằm trong URL (/users/{id})

Named Route: đặt tên để tiện redirect (route('profile', ['id' => 5]))

Route Group: gom nhóm route có cùng prefix (/admin/...) hoặc middleware

Middleware: xác thực, bảo mật trước khi route xử lý

Resource / RESTful Route: tự tạo đủ 7 route chuẩn (index, create, store, show, edit, update, destroy)

Route Caching (Laravel): tăng tốc độ tải route khi deploy.

💡 Tóm gọn: Route là bản đồ của ứng dụng web, định nghĩa “đi URL nào → chạy code nào”. Khi học về route, bạn quan tâm tới:

HTTP method

Tham số trên đường dẫn

Middleware, bảo mật

Tên route, route group, RESTful