---
title: "Worklog Tuần 14"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.14. </b> "
---

### Mục tiêu tuần 14:

* Tách yêu cầu từ trình duyệt, sự kiện tệp và tác vụ theo lịch.
* Xác định nơi kiểm tra danh tính và lưu giao dịch.
* Xem xét quyền truy cập và chi phí theo từng luồng.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Ngày tham dự sự kiện đã xác nhận. Các ngày làm dự án là lịch dự kiến để đối chiếu.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Vẽ đường đi của một lần nhập tay từ React qua API Gateway tới Lambda và DynamoDB. Đặt Cognito tại bước đăng nhập và đánh dấu nơi API kiểm tra token. | 28/09/2026 | 28/09/2026 | [API Gateway – Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Thứ Ba | Em tham dự AWS Cloud and AI Day Hanoi qua Watch Party tại Bitexco, TP.HCM. Em theo dõi chương trình phát trực tiếp từ Hà Nội và ghi lại chủ đề Builders x AI trong bài thu hoạch. | 29/09/2026 | 29/09/2026 | [Event 1](../../4-eventparticipated/4.1-event1/) |
| Thứ Tư | Trên sơ đồ draw.io, tách đường gửi JWT tới API khỏi đường tải tệp tới S3. Ghi rõ lúc nào trình duyệt cần hỏi lại trạng thái xử lý. | 30/09/2026 | 30/09/2026 | [S3 – Presigned POST](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Thứ Năm | Đặt Textract ở nhánh hóa đơn và Transcribe ở nhánh ghi âm. So sánh quyền đọc tệp của từng hàm và các đơn vị tính phí theo trang, thời lượng và token Bedrock. | 01/10/2026 | 01/10/2026 | [Textract – Pricing](https://aws.amazon.com/textract/pricing/) · [Transcribe – Pricing](https://aws.amazon.com/transcribe/pricing/) · [Bedrock – Pricing](https://aws.amazon.com/bedrock/pricing/) |
| Thứ Sáu | Em tham dự Fireside Chat with Dr. Werner Vogels lúc 09:00 tại TP.HCM. Câu chuyện về nguồn gốc DynamoDB gợi cho em câu hỏi ứng dụng cần đọc dữ liệu theo cách nào thường xuyên nhất. | 02/10/2026 | 02/10/2026 | [Event 2](../../4-eventparticipated/4.2-event2/) |

### Kết quả đạt được tuần 14:

* Khi trình bày sơ đồ, em có thể chỉ ra yêu cầu nào kết thúc ngay với phản hồi API và yêu cầu nào để lại một job cần theo dõi.
* Em tách lịch nhắc và báo cáo tuần khỏi phiên trình duyệt để chúng vẫn được kích hoạt khi người dùng đóng ứng dụng.
* Em biết cách giải thích vì sao chi phí đọc hóa đơn phụ thuộc số trang, trong khi phần xử lý ngôn ngữ còn phụ thuộc lượng token.
