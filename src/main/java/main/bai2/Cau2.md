| Thành phần  | Giá trị                      | Ý nghĩa               |
| ----------- | ---------------------------- | --------------------- |
| Status Line | HTTP/1.1 201 Created         | Kết quả xử lý request |
| Headers     | Date, Content-Type, Location | Thông tin phản hồi    |
| Body        | JSON sản phẩm                | Dữ liệu server trả về |

Ý nghĩa các Header
Date: Thời gian server gửi response.
Content-Type: application/json: Dữ liệu trả về ở định dạng JSON.
Location: /api/sanpham/101: Đường dẫn của tài nguyên mới vừa được tạo.
Mã trạng thái 201 Created thuộc nhóm 2xx Success.