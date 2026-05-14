Phần 1 - Phân tích logic
1. Vai trò của HTTP Status Codes
HTTP Status Codes đóng vai trò là "ngôn ngữ chung" giữa Server và Client. 
Thay vì phải đọc nội dung (Body) để biết chuyện gì đã xảy ra, Client chỉ cần nhìn vào mã số ở Header:
2xx (Success): Thành công 
4xx (Client Error): Lỗi từ phía người dùng 
5xx (Server Error): Lỗi từ phía hệ thống.
Nếu trả về null hoặc một chuỗi trống {} với mã 200 OK, Client sẽ tưởng rằng yêu cầu thành công và cố gắng phân tích (parse) dữ liệu đó. 
Điều này dẫn đến các lỗi logic ở Frontend như "Cannot read property of null" hoặc hiển thị màn hình trắng .

2. Tại sao cần Jackson Dataformat XML?
Mặc định, Spring Boot sử dụng thư viện Jackson để chuyển đổi Java Object sang JSON. 
Tuy nhiên, cấu trúc của XML phức tạp hơn (cần thẻ đóng/mở, root element). 
Thư viện jackson-dataformat-xml cung cấp các bộ giải mã cần thiết để Spring có thể hiểu và chuyển đổi dữ liệu 
sang định dạng .xml khi Client yêu cầu thông qua Header Accept.