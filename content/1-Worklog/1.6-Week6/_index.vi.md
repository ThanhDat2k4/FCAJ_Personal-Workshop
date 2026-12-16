---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* **[Đề xuất — cần xác nhận]** API serverless với Lambda và API Gateway. Mình muốn lần theo một yêu cầu qua backend serverless nhỏ và biết nên kiểm tra ở đâu khi phản hồi khác dự kiến.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Theo bài Serverless Bookstore để xác định vai trò của Lambda, S3 và DynamoDB. Phác thảo nơi xử lý đầu vào và nơi dữ liệu được lưu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Serverless Bookstore](https://000078.awsfcaj.com/) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Dùng sự kiện mẫu để gọi hàm Lambda của lab. Kiểm tra phản hồi và tìm lượt gọi tương ứng trong CloudWatch Logs. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Serverless Bookstore](https://000078.awsfcaj.com/) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Xem cách API Gateway chuyển yêu cầu đến Lambda. Dùng yêu cầu mẫu để đối chiếu nội dung phản hồi và mã trạng thái HTTP. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Lambda, API Gateway và SAM](https://000066.awsfcaj.com/) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Đọc bài lab Cognito và lần theo bước đăng nhập trước khi gọi API được bảo vệ. Xác định token được đính kèm ở đâu trong yêu cầu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Cognito](https://000081.awsfcaj.com/) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Xem cấu trúc template AWS SAM và mục dọn tài nguyên của bài lab. Liệt kê tài nguyên cần kiểm tra sau khi dọn và lưu ví dụ API để tham khảo khi làm workshop. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Lambda, API Gateway và SAM](https://000066.awsfcaj.com/) · [Kiểm tra template SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html) |

### Kết quả đạt được tuần 6:

* **[Đề xuất — cần xác nhận]** Mình có thể lần theo một yêu cầu từ route trên API Gateway đến hàm Lambda và giải thích cách đầu ra của hàm trở thành mã trạng thái HTTP và nội dung phản hồi khi dùng tích hợp Lambda proxy.
* **[Đề xuất — cần xác nhận]** Mình giải thích được cách người gọi đăng nhập qua Cognito và gửi token trong header `Authorization`. Cognito authorizer trên API Gateway kiểm tra token trước khi yêu cầu đến hàm Lambda của route được bảo vệ.
* **[Đề xuất — cần xác nhận]** Khi API trả kết quả khác dự kiến, mình biết cách tìm lượt gọi Lambda tương ứng trong CloudWatch Logs bằng log group của hàm, thời điểm gọi và Lambda request ID nếu có.
