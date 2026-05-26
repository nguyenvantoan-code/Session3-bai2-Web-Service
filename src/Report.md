1. Các thành phần trong HTTP Request
   Request:
   POST /api/sanpham HTTP/1.1
   Host: example.com
   Content-Type: application/json
   Authorization: Bearer abc123
   Content-Length: 48

{"ten":"Laptop","gia":15000000,"tonkho":10}
Các thành phần:
a) Method
POST
Dùng để gửi dữ liệu lên server.
Thường dùng để tạo mới dữ liệu.
b) URL
/api/sanpham
Đường dẫn tài nguyên cần truy cập.
Ở đây là API quản lý sản phẩm.
c) Version HTTP
HTTP/1.1
Phiên bản giao thức HTTP đang sử dụng.
d) Headers
Header 1:
Host: example.com

Ý nghĩa:

Xác định tên miền của server nhận request.
Header 2:
Content-Type: application/json

Ý nghĩa:

Cho biết dữ liệu gửi đi có định dạng JSON.
Header 3:
Authorization: Bearer abc123

Ý nghĩa:

Chứa token xác thực người dùng.
Bearer abc123 là access token.
Header 4:
Content-Length: 48

Ý nghĩa:

Độ dài dữ liệu body tính theo byte.
e) Body
{"ten":"Laptop","gia":15000000,"tonkho":10}

Ý nghĩa:

Dữ liệu sản phẩm gửi lên server.
Bao gồm:
tên sản phẩm
giá
tồn kho
2. Các thành phần trong HTTP Response
   Response:
   HTTP/1.1 201 Created
   Date: Mon, 10 Apr 2025 07:30:00 GMT
   Content-Type: application/json
   Location: /api/sanpham/101

{"id":101,"ten":"Laptop","gia":15000000,"tonkho":10}
Các thành phần:
a) Status Line
HTTP/1.1 201 Created

Gồm:

HTTP version
Status code
Status message
b) Headers
Header 1:
Date: Mon, 10 Apr 2025 07:30:00 GMT
Thời gian server phản hồi.
Header 2:
Content-Type: application/json
Dữ liệu trả về là JSON.
Header 3:
Location: /api/sanpham/101
Đường dẫn tài nguyên vừa được tạo.
c) Body
{"id":101,"ten":"Laptop","gia":15000000,"tonkho":10}
Dữ liệu sản phẩm sau khi tạo thành công.
Mã trạng thái 201 Created
Thuộc nhóm:
2xx Success

Ý nghĩa:

Request đã được xử lý thành công.
Server đã tạo mới tài nguyên.
3. Nếu GET /api/sanpham/999 nhưng sản phẩm không tồn tại

Mã trạng thái trả về:

404 Not Found

Ý nghĩa:

Server không tìm thấy tài nguyên được yêu cầu.
4. Khi server gặp lỗi xử lý không xác định

Mã trạng thái thường dùng:

500 Internal Server Error

Ý nghĩa:

Server gặp lỗi nội bộ trong quá trình xử lý request.
Đây là lỗi thuộc nhóm:
5xx Server Error