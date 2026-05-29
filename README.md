

//1 khách sạn quy mô vừa đang cần số hóa quy trình quản lý đặt phòng của mình. hiện tại, họ cần xây dựng 1 hệ thống backend

// cốt lõi cung cấp các Restful API để phía frontend(web/app) có thể giao tiếp
//hệ thống này giúp nhân viên lễ tân quản lý thông tin phòng, theo dõi tình trạng đặt phòng/trả phòng
// và hỗ trợ khách hàng tìm kiếm phòng phù hợp 1 cách dễ dàng

//yêu cầu chức năng
//1. thực thể(entities):
//room:id, roomNumber, roomType, pricePerNight, status(AVAILABLE, BOOKED), isDeleted


//2. các API cần thực hiện:
//2.1 quản lý room:
//API thêm mới room(phải validate)
//Api lấy danh sách room
//API cập nhật thông tin phòng toàn bộ(phải validate)
//API cập nhật thông tin phòng 1 phần(phải validate)
//API xóa phòng (chọn 1 trong 2 cơ chế: soft delete hoặc hard delete)

//2.2 truy vấn nâng cao:
//API tìm kiếm phòng theo số phòng(roomNumber) hoặc loại phòng(roomType)
//tích hợp vào API lấy danh sách đã được đề cập ở trên

//Yêu cầu kĩ thuật và logic:
//A. Aspect Oriented Programming(AOP):
//yêu cầu áp dụng AOP để thiết lập cơ chế kiểm soát log. cụ thể: hệ thống phải tự động log ra console thông tin
// về Method Name mỗi khi có luồng dữ liệu gọi vào các chức năng thêm mới hoặc cập nhật của Room
//B. Validation:
//Bắt buộc áp dụng cơ chế Validation dữ liệu đầu vào cho các API
//Room: các trường roomNumber và roomType không được để trống, trường pricePerNight phải có giá trị lớn hơn 0

//C.Exception Handling:
//Xây dựng cơ chế xử lý ngoại lệ toàn cục(Global Exception Handling) cho toàn bộ dự án
//Lỗi Validation: khi client gửi lên dữ liệu không thỏa mãn các điều kiện ở mục B, hệ thống
// phải tự động bắt lỗi và trả về HTTP Status 400(Bad Request), kèm theo danh sách chi tiết các trường dữ liệu vi phạm và thông báo lỗi tương ứng
// Lỗi Not Found: khi client thực hiện các theo tác (truy vấn, cập nhật, xóa), hệ thống
// phải tự động bắt lỗi và trả về HTTP Status 404(Not Found)


//Cấu trúc mã nguồn:
// Áp dụng chuẩn kiến trúc Monolithic nhiều tầng(Controller -> Service -> Repository)
//Bắt buộc sử dụng DTO làm đữ liệu giao tiếp thay vì trả trực tiếp Entity ra ngoài

//Cấu trúc dự án và khởi tạo:
// sử dụng Request/Response cho các API; không trả trực tiếp Entity ra Controller
//API thêm mới (POST /api/v1/rooms)
//API lấy danh sách (GET /api/v1/rooms)
//API cập nhật toàn bộ (PUT /api/v1/rooms/{id})
//API cập nhật 1 phần (PUT /api/v1/rooms/{id})
//API xóa (DELETE /api/v1/rooms/{id})
