1. Khởi tạo Request mới

Mở ứng dụng Postman, nhấn vào nút + (New tab) hoặc New -> HTTP Request để bắt đầu.

2. GET tất cả bài viết

Method: Đổi thành GET.

URL: Nhập https://jsonplaceholder.typicode.com/posts

Hành động: Nhấn nút Send màu xanh.

Kết quả nhận được: Ở khu vực Response bên dưới, bạn sẽ thấy Status hiển thị 200 OK. Phần Body sẽ đổ ra một mảng JSON chứa 100 đối tượng bài viết. Chuyển sang tab Headers ở phần Response, bạn sẽ thấy dòng Content-Type: application/json; charset=utf-8.

3. GET một bài viết cụ thể

Method: Giữ nguyên GET.

URL: Thêm /1 vào cuối đường dẫn thành https://jsonplaceholder.typicode.com/posts/1

Hành động: Nhấn Send.

Kết quả nhận được: Phần Body lúc này thu gọn lại, chỉ hiển thị đúng một đối tượng JSON có "id": 1.

4. POST tạo bài viết mới (Dựa theo ảnh bạn cung cấp)

Method: Đổi thành POST.

URL: Xóa đuôi /1 đi, trở lại thành https://jsonplaceholder.typicode.com/posts

Cấu hình Body: Ngay dưới thanh URL, chọn tab Body ➔ Chọn raw ➔ Ở thẻ dropdown cuối cùng (thường để là Text), bấm chọn JSON.

Nhập liệu: Dán đoạn code :

JSON
{
"title": "Bai tap Postman",
"body": "Noi dung bai viet",
"userId": 1
}
Hành động: Nhấn Send.

Kết quả nhận được: Status sẽ báo 201 Created (Tạo thành công). Response Body trả về chính object bạn vừa gửi lên nhưng được Server cấp thêm cho một "id": 101.

5. DELETE một bài viết

Method: Đổi thành DELETE.

URL: Trỏ lại vào bài viết số 1 https://jsonplaceholder.typicode.com/posts/1

Hành động: Nhấn Send.

Kết quả nhận được: Status báo 200 OK. Body trả về một object rỗng {}. (Lưu ý: Vì đây là API giả lập - Fake REST API, nó sẽ báo thành công để bạn biết luồng đi đã đúng, nhưng dữ liệu thật trên server của họ không hề bị xóa).