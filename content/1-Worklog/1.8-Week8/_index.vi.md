---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* **[Đề xuất — cần xác nhận]** Mình muốn hiểu các bước từ lúc người dùng đăng nhập đến khi API chấp nhận yêu cầu.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Vẽ lại vị trí của user pool, app client và các bước đăng nhập trong bài Cloud Journey. Đánh dấu lúc client nhận token. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Cognito](https://000081.awsfcaj.com/) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** So sánh mục đích và thời hạn của ID token, access token và refresh token qua các ví dụ trong tài liệu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Token của Cognito user pool](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Lần theo cách Cognito authorizer được gắn cho một phương thức REST API cần bảo vệ. Xác định header mang token trong yêu cầu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cognito authorizer cho REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Cloud Journey: Cognito](https://000081.awsfcaj.com/) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Chuẩn bị yêu cầu có token hợp lệ, thiếu token và token hết hạn cho cùng một route. Ghi phản hồi dự kiến của từng trường hợp. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cognito authorizer cho REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Token của Cognito user pool](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Phác thảo luồng đăng nhập và gọi API. Ghi thông tin người gọi mà backend có thể đọc sau khi authorizer chấp nhận token. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cognito authorizer cho REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Token của Cognito user pool](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |

### Kết quả đạt được tuần 8:

* **[Đề xuất — cần xác nhận]** Mình mô tả được vai trò của user pool và app client, đồng thời phân biệt ID token, access token và refresh token theo mục đích.
* **[Đề xuất — cần xác nhận]** Mình có thể lần theo token từ lúc đăng nhập đến authorizer và dự đoán phản hồi của API được bảo vệ khi thiếu token hoặc token đã hết hạn.
