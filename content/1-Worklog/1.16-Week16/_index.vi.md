---
title: "Worklog Tuần 16"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.16. </b> "
---

### Mục tiêu tuần 16:

* **[Đề xuất — cần xác nhận]** Mình muốn yêu cầu vào API được bảo vệ mang theo danh tính người gọi để backend đọc và ghi đúng dữ liệu của người đó.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Lập luồng đăng ký, xác nhận email và đăng nhập. Xác định trạng thái cần thấy sau mỗi bước. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Cloud Journey: Cognito](https://000081.awsfcaj.com/) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Xác định token nằm ở đâu trong yêu cầu được bảo vệ và ánh xạ claim `sub` đã xác thực thành mã người dùng ứng dụng. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cognito authorizer cho REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Token của Cognito user pool](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Đối chiếu route nhập chi tiêu, cấp URL tải tệp, liệt kê khoản chi và đặt hạn mức với đầu vào và hàm xử lý dự kiến. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Tích hợp Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Chuẩn bị ca có token hợp lệ, thiếu token và token đã hết hạn. Ghi phản hồi nào sẽ xuất hiện trước khi Lambda được gọi. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cognito authorizer cho REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Tích hợp Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Soạn bước lần theo một yêu cầu được chấp nhận đến log Lambda mà không lưu token vào ảnh hoặc ghi chú. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Log Lambda trên CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) · [Cognito authorizer cho REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |

### Kết quả đạt được tuần 16:

* **[Đề xuất — cần xác nhận]** Mình giải thích được luồng từ đăng nhập Cognito đến gọi API được bảo vệ và nơi backend đọc mã người dùng đã xác thực.
* **[Đề xuất — cần xác nhận]** Mình biết cách phân biệt yêu cầu bị authorizer từ chối với yêu cầu đã qua API nhưng bị hàm Lambda từ chối.
