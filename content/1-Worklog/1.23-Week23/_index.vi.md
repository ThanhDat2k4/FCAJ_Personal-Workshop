---
title: "Worklog Tuần 23"
date: 2024-01-01
weight: 13
chapter: false
pre: " <b> 1.23. </b> "
---

### Mục tiêu tuần 23:

* Đối chiếu hạ tầng với cấu hình frontend sau khi phát hành.
* Kiểm tra API, dữ liệu và bản nháp trên môi trường AWS.
* Phân biệt kết quả kiểm tra ứng dụng và cảnh báo vận hành.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Mốc 30/11 và 05/12 đã xác nhận. Từ 01/12 đến 04/12, em tạm sắp xếp các kết quả sau phát hành theo chủ đề vì hồ sơ chưa ghi ngày của từng phép thử. Kết quả kiểm thử và dự toán lấy từ hồ sơ FinMate AI (chương 16, 20 và 21). Các liên kết trong bảng giải thích cách dùng dịch vụ.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Em cập nhật GSI2, triển khai stack tại Singapore và phát hành bản ZIP của frontend trên Amplify Hosting. Sau khi đổi AppOrigin, em kiểm tra tuyến cảnh báo bằng SetAlarmState lúc 22:34. Hồ sơ ghi nhận action thành công và người nhận xác nhận email. | 30/11/2026 | 30/11/2026 | [SAM deploy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html) · [Amplify – Manual deploys](https://docs.aws.amazon.com/amplify/latest/userguide/manual-deploys.html) · [CloudWatch – SetAlarmState](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_SetAlarmState.html) |
| Thứ Ba | Đối chiếu kiểm tra sau phát hành với cấu hình Cognito và CORS. Hồ sơ ghi nhận đăng nhập SRP thành công, preflight trả 200 và API được bảo vệ trả 401 khi thiếu token. | 01/12/2026 | 01/12/2026 | [Amplify – Sign in](https://docs.amplify.aws/react/frontend/auth/sign-in/) · [API Gateway – CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Thứ Tư | Đối chiếu kết quả API với sổ thử có 120.000 đồng tiền thu và 30.000 đồng tiền chi. Kiểm tra phản hồi khi gửi lại cùng khóa, xác nhận lần hai và hai thông báo hạn mức trong ứng dụng. | 02/12/2026 | 02/12/2026 | [Lambda – Idempotency](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) · [DynamoDB – TransactWriteItems](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html) · [DynamoDB – Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Thứ Năm | So sánh hai mẫu sau phát hành từ lúc S3 trả 204 đến khi có nháp. JPEG cho khoản 40.000 đồng sau 6,2 giây. WebM tổng hợp cho hai khoản 12.000 và 8.000 đồng sau 16,6 giây. | 03/12/2026 | 03/12/2026 | [S3 – Presigned POST](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html) · [Textract – AnalyzeExpense](https://docs.aws.amazon.com/textract/latest/APIReference/API_AnalyzeExpense.html) · [Transcribe – Start job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) |
| Thứ Sáu | Rà kết quả trên Chrome từ đăng nhập đến hủy nháp ảnh và việc dọn hai tài khoản QA. Đối chiếu dự toán tháng 11 với giả định 1.000 trang hóa đơn. | 04/12/2026 | 04/12/2026 | [Cognito – AdminDeleteUser](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_AdminDeleteUser.html) · [Textract – Pricing](https://aws.amazon.com/textract/pricing/) |
| Thứ Bảy | Em tham dự AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City. Ban đầu em còn lúng túng khi dùng Kiro Crew. Trong 90 phút thi Build Time, em dùng Kiro và quy trình Agent Works để hoàn thành đủ chức năng của webshop fullstack Take Ownership và nộp bài thành công. | 05/12/2026 | 05/12/2026 | [Event 6](../../4-eventparticipated/4.6-event6/) · [Take Ownership](https://github.com/ThanhDat2k4/take-ownership-Thanhdat) |

### Kết quả đạt được tuần 23:

* Em đối chiếu được chênh lệch 90.000 đồng của ca API. Gửi lại cùng khóa trả về job cũ, còn xác nhận lần hai trả 409. Hai mốc 80% và 100% đều có thông báo trong ứng dụng.
* Phép thử thủ công ngày 30/11 giúp em xác nhận đường gửi cảnh báo hệ thống tới hộp thư. Em vẫn cần kiểm tra riêng lỗi HTTP 500 mà hàm đã bắt và trả về.
* Khi dọn tài khoản thử, em phân biệt phản hồi 202 với kết quả cuối. Hồ sơ ghi nhận Cognito trả UserNotFound sau khi worker xử lý hai tài khoản QA.
* Em đọc mức 13,05 USD/tháng trước thuế như một dự toán. Riêng 1.000 trang Textract đã chiếm 10 USD theo giả định tháng 11.
