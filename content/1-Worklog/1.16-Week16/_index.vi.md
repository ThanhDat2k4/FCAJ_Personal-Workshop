---
title: "Worklog Tuần 16"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.16. </b> "
---

### Mục tiêu tuần 16:

* Theo dõi phiên đăng nhập từ React đến API.
* Xác định nguồn danh tính mà backend tin cậy.
* Phân biệt lỗi xác thực với lỗi truy cập dữ liệu.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Lịch phân bổ công việc theo ngày cần đối chiếu lại.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Đối chiếu biểu mẫu đăng ký và màn hình nhập mã xác nhận với các lời gọi Amplify Auth. Tách bước xác nhận email khỏi đăng nhập bằng mật khẩu. | 12/10/2026 | 12/10/2026 | [Amplify – Sign up](https://docs.amplify.aws/react/frontend/auth/sign-up/) · [Amplify – Sign in](https://docs.amplify.aws/react/frontend/auth/sign-in/) |
| Thứ Ba | Xem cách User Pool và App Client được khai báo trong SAM. Tìm các giá trị đầu ra cần chuyển sang cấu hình frontend. | 13/10/2026 | 13/10/2026 | [Cognito – App clients](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html) · [CloudFormation – Outputs](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html) |
| Thứ Tư | Lần theo cách ứng dụng lấy ID token từ phiên và gửi qua Authorization. So sánh GET /health với GET /me khi thiếu token. | 14/10/2026 | 14/10/2026 | [Cognito – ID token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Thứ Năm | Tìm hiểu cách Lambda lấy sub từ claims của Cognito để tạo khóa người dùng. Xem cách phân trang khi truy vấn sổ giao dịch. | 15/10/2026 | 15/10/2026 | [Cognito – ID token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) · [DynamoDB – Pagination](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html) |
| Thứ Sáu | Soạn tình huống hai tài khoản cùng mở lịch sử. Tách kiểm tra đăng nhập thành công khỏi kiểm tra mỗi tài khoản chỉ thấy các khoản của mình. | 16/10/2026 | 16/10/2026 | [Lambda – Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |

### Kết quả đạt được tuần 16:

* Em biết một yêu cầu thiếu token có thể dừng ở API Gateway với mã 401. Khi đó em sẽ kiểm tra header trước khi tìm log trong Lambda.
* Em dùng sub đã được xác thực để xác định chủ sổ ở backend. Việc ẩn giao dịch trên giao diện không đủ để bảo vệ dữ liệu.
* Em tách kết quả đăng nhập SRP bằng tài khoản thử khỏi bước nhận OTP qua email. Bước nhận mã thực tế vẫn cần bằng chứng riêng.
