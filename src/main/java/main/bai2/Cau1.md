| Thành phần   | Giá trị                                           | Ý nghĩa                            |
| ------------ | ------------------------------------------------- | ---------------------------------- |
| Method       | POST                                              | Dùng để gửi dữ liệu mới lên server |
| URL          | /api/sanpham                                      | Đường dẫn tài nguyên API sản phẩm  |
| HTTP Version | HTTP/1.1                                          | Phiên bản giao thức HTTP           |
| Headers      | Host, Content-Type, Authorization, Content-Length | Thông tin bổ sung cho request      |
| Body         | JSON sản phẩm                                     | Dữ liệu client gửi lên server      |

Giải thích các Header
Host: example.com: Xác định tên miền của server nhận request.
Content-Type: application/json: Cho server biết dữ liệu gửi lên đang ở định dạng JSON.
Authorization: Bearer abc123: Gửi token xác thực để chứng minh người dùng đã đăng nhập hoặc có quyền truy cập.
Content-Length: 48: Kích thước phần body của request (đơn vị byte).