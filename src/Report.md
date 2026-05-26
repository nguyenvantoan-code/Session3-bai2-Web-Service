1. Khái niệm Web Service

Web Service là một hệ thống cho phép các ứng dụng khác nhau giao tiếp và trao đổi dữ liệu với nhau thông qua mạng Internet hoặc mạng nội bộ.

Các ứng dụng có thể được viết bằng ngôn ngữ khác nhau như Java, C#, Python,...
Dữ liệu thường được truyền dưới dạng JSON hoặc XML.
Web Service giúp các hệ thống kết nối và chia sẻ dữ liệu dễ dàng.
Ví dụ thực tế:
Ứng dụng thời tiết lấy dữ liệu từ server thời tiết qua API.
Ứng dụng đặt đồ ăn kết nối với hệ thống thanh toán online.
Facebook Login cho phép website đăng nhập bằng tài khoản Facebook.
2. Bảng so sánh SOAP và REST
   Tiêu chí	SOAP	REST
   Giao thức truyền tải	Chủ yếu dùng HTTP, SMTP	Chủ yếu dùng HTTP
   Định dạng dữ liệu chính	XML	JSON, XML
   Trạng thái	Stateful hoặc Stateless	Stateless
   Tính dễ dàng triển khai	Phức tạp hơn	Đơn giản hơn
   Tốc độ xử lý	Chậm hơn do XML nặng	Nhanh hơn
   Độ phổ biến	Ít phổ biến hơn hiện nay	Rất phổ biến
3. Chuyển JSON sang XML
   JSON:
   {
   "sinhvien": {
   "maso": "SV001",
   "hoten": "Nguyen Van A",
   "diem": [8.5, 7.0, 9.0]
   }
   }
   XML tương ứng:
   <sinhvien>
   <maso>SV001</maso>
   <hoten>Nguyen Van A</hoten>

   <diem>8.5</diem>
   <diem>7.0</diem>
   <diem>9.0</diem>
   </sinhvien>
4. Ưu điểm của JSON so với XML
1. Dung lượng nhẹ hơn
   JSON ngắn gọn hơn XML.
   Giúp truyền dữ liệu nhanh hơn qua mạng.
2. Dễ đọc và dễ viết
   Cú pháp JSON đơn giản, dễ hiểu.
   Lập trình viên thao tác thuận tiện hơn.
3. Xử lý nhanh hơn
   JavaScript hỗ trợ JSON trực tiếp.
   Phân tích dữ liệu nhanh hơn XML.
4. Phổ biến trong REST API
   Hầu hết Web Service hiện nay dùng JSON vì hiệu quả và tốc độ cao.