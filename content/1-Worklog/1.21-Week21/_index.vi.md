---
title: "Worklog Tuần 21"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.21. </b> "
---

### Mục tiêu tuần 21:

* **[Đề xuất — cần xác nhận]** Mình muốn người dùng trên điện thoại nhập được khoản chi và biết kết quả sẽ hiện ở đâu.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Phác thảo màn hình đăng nhập và dashboard trên điện thoại. Đánh dấu vị trí hạn mức, tổng chi tháng và giao dịch gần đây. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Cognito authorizer cho REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Nối ô nhập văn bản và thông báo kết quả với API chi tiêu. Soạn phản hồi cho trường hợp chấp nhận, thiếu hoặc sai dữ liệu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Tích hợp Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Nối nút camera và micro với luồng tải tệp. Ghi trạng thái giao diện khi trình duyệt từ chối quyền hoặc tệp còn đang tải. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [MediaRecorder](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder) · [Presigned URL của Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Chuẩn bị dữ liệu nhỏ có hai danh mục và một hạn mức tháng. Tính tổng chi, phần trăm hạn mức và tổng theo danh mục dự kiến trên dashboard. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Điều kiện khóa DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Viết kịch bản dùng điện thoại để nhập văn bản, hóa đơn và giọng nói. Xác định vị trí kiểm tra giao dịch cuối và trạng thái cần hiện trong lúc chờ phiên âm. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [MediaRecorder](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder) |

### Kết quả đạt được tuần 21:

* **[Đề xuất — cần xác nhận]** Mình có thể nối mỗi nút nhập liệu với luồng xử lý tương ứng và mô tả trạng thái cần báo khi đang tải tệp hoặc chờ phiên âm.
* **[Đề xuất — cần xác nhận]** Mình biết cách đối chiếu tổng chi và tỷ trọng từng danh mục trên dashboard với một bộ giao dịch mẫu đã biết.
