---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Phân biệt xác thực người dùng với kiểm tra quyền xem từng bản ghi.
* Đọc cách khai báo hàm và nguồn kích hoạt trong ứng dụng serverless.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Em đọc cấu hình user pool và app client. Đối chiếu các trường đăng ký với thông tin người dùng cần xác minh trước lần đăng nhập đầu tiên. | 07/09/2026 | 07/09/2026 | [User pool](https://000081.awsfcaj.com/vi/2-create-user-pool/) · [Cognito API](https://000081.awsfcaj.com/vi/3-create-api-and-lambda-function/) |
| 3 | Em lần theo các màn hình đăng ký, xác nhận và đăng nhập. Với token mẫu, em tìm thông tin định danh và thời điểm hết hạn để hiểu ứng dụng gửi gì khi gọi API. | 08/09/2026 | 08/09/2026 | [Frontend](https://000081.awsfcaj.com/vi/4-test-front-end/) · [Cognito tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| 4 | Em xem cách gắn Cognito authorizer vào một phương thức REST API. Lập các tình huống cần kiểm tra khi thiếu token, token hết hạn và người dùng yêu cầu dữ liệu của tài khoản khác. | 09/09/2026 | 09/09/2026 | [REST API authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| 5 | Em đọc mẫu lọc sự kiện theo source và detail-type của EventBridge. So sánh cách chọn sự kiện với ví dụ SNS chuyển một đơn hàng tới nhiều hàng đợi SQS. | 10/09/2026 | 10/09/2026 | [EventBridge patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) · [SNS fan-out](https://000077.awsfcaj.com/vi/3-simplesubpub/3.2-order-fanout/) |
| 6 | Em đọc mẫu AWS SAM và ghép từng đường dẫn API với hàm xử lý. Em đánh dấu phần cấu hình cần đổi nếu thêm một phương thức mới trên cùng đường dẫn. | 11/09/2026 | 11/09/2026 | [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) · [Backend](https://000066.awsfcaj.com/vi/3-deployapp/3.2-backend/3.2.1-infrastructure/) |

### Kết quả đạt được ở tuần 11:

* Em biết vì sao một người đăng nhập hợp lệ vẫn có thể bị từ chối khi xem giao dịch của người khác. Sau khi kiểm tra token, ứng dụng còn phải kiểm tra chủ sở hữu giao dịch.
* Khi đọc sơ đồ serverless, em có thể lần từ một yêu cầu HTTP đến hàm xử lý trong mẫu SAM. Với EventBridge, em sẽ xem sự kiện có khớp quy tắc trước khi kiểm tra đích nhận.
