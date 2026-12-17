---
title: "Worklog Tuần 24"
date: 2024-01-01
weight: 14
chapter: false
pre: " <b> 1.24. </b> "
---

### Mục tiêu tuần 24:

* Đối chiếu sơ đồ với các đường gọi trong SAM.
* Viết các bước kiểm chứng để người đọc tự đánh giá kết quả.
* Chuẩn bị phần xử lý lỗi và dọn tài nguyên lab.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Đây là lịch đề xuất để rà lại công việc đến hết 11/12. Các bước kiểm tra lịch chạy được trình bày dưới dạng hướng dẫn.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Đối chiếu sơ đồ với cách SAM khai báo hàm và nguồn sự kiện. Nhóm các hàm theo REST, xử lý tệp và lịch chạy, rồi giải thích vì sao một hàm có thể phục vụ nhiều đường dẫn. | 07/12/2026 | 07/12/2026 | [SAM – Function](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-resource-function.html) · [API Gateway – Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) · [EventBridge – Transcribe](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-transcribe.html) |
| Thứ Ba | Soạn cách kiểm tra lịch nhắc ngày và báo cáo tuần. Chọn đúng FunctionName, múi giờ và khoảng quan sát cho Invocations và Errors, rồi tách bước kiểm tra thư. | 08/12/2026 | 08/12/2026 | [Lambda – Metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) · [SNS – Email](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) · [Scheduler – Cron](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) |
| Thứ Tư | Rà hướng dẫn tạo môi trường lab riêng, chạy kiểm tra SAM và lấy Outputs cho frontend. Đối chiếu origin của lab với cổng 5175 trước khi thử đăng nhập. | 09/12/2026 | 09/12/2026 | [SAM validate](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html) · [SAM build](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-build.html) · [CloudFormation – Outputs](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html) |
| Thứ Năm | Chuẩn bị kịch bản demo song ngữ từ hai khoản chi đến bản nháp, hạn mức và biểu đồ tuần. Ghi rõ trạng thái sổ cần có trước mỗi bước để người đọc tự tính kết quả. | 10/12/2026 | 10/12/2026 | [Lambda – Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) · [DynamoDB – Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Thứ Sáu | Rà hướng dẫn xử lý lỗi và dọn lab. Kiểm tra đúng tài khoản, bucket thử và stack trước khi đề cập thao tác xóa. Liệt kê riêng tài nguyên ngoài stack như Amplify Hosting. | 11/12/2026 | 11/12/2026 | [S3 – Empty bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html) · [CloudFormation – Delete stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html) · [SAM delete](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-delete.html) |

### Kết quả đạt được tuần 24:

* Em có thể giải thích sơ đồ theo ba điểm bắt đầu là yêu cầu API, tệp được tải lên và lịch chạy. Cách đọc này giúp em tìm đúng handler khi cần kiểm tra một chức năng.
* Em tách bằng chứng Lambda được gọi khỏi bằng chứng người dùng nhận thư. Để kết luận về email, em còn phải kiểm tra điều kiện nhận, đăng ký SNS và hộp thư.
* Trong hướng dẫn, em dùng số tiền và trạng thái cụ thể làm điểm kiểm tra. Em cũng nêu rõ giới hạn của dữ liệu thử, nhất là khi dùng âm thanh tổng hợp thay cho micro thật.
