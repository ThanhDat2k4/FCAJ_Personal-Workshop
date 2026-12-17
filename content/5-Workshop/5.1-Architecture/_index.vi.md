---
title : "Kiến trúc và luồng dữ liệu"
date : 2024-01-01 
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

# Từ câu nhập đến sổ chi tiêu

![Sơ đồ FinMate AI với 15 hàm Lambda và luồng dữ liệu](../../../images/5-Workshop/finmate-ai.png)

[Phóng to sơ đồ gốc](https://github.com/ThanhDat2k4/FinMate-AI/blob/898c4992dcc9c229317dab3170e601c0ff484d0f/docs/architecture/FinMate-AI.png). Đọc nét liền theo chiều yêu cầu, nét đứt theo sự kiện hoặc lịch chạy và nét chấm cho các lượt đọc, log và chỉ số.

#### Ba đường vào, một bước xác nhận

1. Amplify Hosting phân phối React PWA qua HTTPS. Sau đăng nhập, trình duyệt gửi JWT cho API Gateway. Cognito authorizer kiểm tra token. Lambda lấy `sub` từ claims để chọn dữ liệu người dùng. Chỉ `GET /health` trong 26 thao tác nghiệp vụ cho phép gọi ẩn danh.
2. Với văn bản, Lambda gọi Nova Lite qua Amazon Bedrock và kiểm tra dữ liệu trả về. Với ảnh hoặc âm thanh, trình duyệt nhận biểu mẫu ký sẵn rồi gửi tệp thẳng lên S3. API không phải chuyển tiếp tệp lớn.
3. Sự kiện ảnh kích hoạt Textract qua ReceiptFunction. Với giọng nói, Transcribe chạy theo lô. EventBridge chuyển trạng thái hoàn tất hoặc thất bại đến hai hàm riêng. Kết quả đọc được chuyển qua Bedrock để chuẩn hóa.
4. Ứng dụng đọc job theo mã. Ở trạng thái `PREVIEW`, bạn có thể sửa hoặc bỏ nháp. Khi xác nhận, JobsFunction kiểm tra trạng thái rồi ghi chi tiêu. Nhập tay đi thẳng qua API chi tiêu.

#### Đọc một tháng trong DynamoDB

Ví dụ minh họa một dòng sau khi lưu. Với `PK = USER#sample` và `begins_with(SK, 'EXPENSE#2026-12-')`, Query chọn chi tiêu tháng 12 của một người. Dùng `LastEvaluatedKey` để đọc tiếp nếu còn trang.

~~~json
{"PK":"USER#sample","SK":"EXPENSE#2026-12-01#sample","spentDate":"2026-12-01","categoryId":"food","merchant":"Ăn sáng","amount":12000,"version":1}
~~~

`JOB#<jobId>` giữ nháp, có TTL 30 ngày và được xóa bất đồng bộ. Khi thay đổi cài đặt, `PUT /me` thêm hoặc gỡ khóa chỉ mục. GSI1 (PROFILE, ALL) phục vụ báo cáo tuần. GSI2 (REMINDER, KEYS_ONLY) chọn người bật nhắc hằng ngày. Hàm nhắc đọc lại hồ sơ trước khi gửi.

#### Đối chiếu Lambda với tác nhân kích hoạt

Có 9 hàm API, 4 hàm xử lý tệp và 2 hàm chạy theo lịch. Bảng lược bỏ OPTIONS. Mỗi dòng ghi một hàm cùng các thao tác dùng chung hàm đó.

| Lambda | Kích hoạt | Giới hạn (giây) |
|---|---|---:|
| MediaUploadFunction | `POST /upload-url` | 30 |
| TextExpenseFunction | `POST /expenses/text` | 30 |
| ExpenseCrudFunction | `GET /health` · `GET /expenses` · `POST /expenses` · `PATCH /expenses/{sk}` · `DELETE /expenses/{sk}` | 30 |
| JobsFunction | `GET /jobs/{jobId}` · `POST /jobs/{jobId}/confirm` · `POST /jobs/{jobId}/discard` | 30 |
| BudgetIncomeCategoryFunction | `GET /budget` · `PUT /budget` · `GET /income` · `POST /income` · `DELETE /income/{sk}` · `GET /categories` · `POST /categories` · `DELETE /categories/{id}` | 30 |
| SummaryExportFunction | `GET /summary` · `GET /export` · `GET /trends/weekly` | 30 |
| MeFunction | `GET /me` · `PUT /me` | 30 |
| NotificationsFunction | `GET /notifications` · `POST /notifications/read` | 30 |
| AccountDeleteFunction | `POST /account/delete` | 120 |
| ReceiptFunction | S3 receipts/ | 60 |
| StartVoiceFunction | S3 voices/ | 30 |
| TranscriptFunction | Transcribe COMPLETED | 60 |
| TranscribeFailedFunction | Transcribe FAILED | 30 |
| WeeklyAdvisorFunction | Scheduler Sun 20:00 | 120 |
| DailyReminderFunction | Scheduler 21:00 | 120 |

Các hàm dùng Python 3.12 và 256 MiB. CloudWatch tập hợp log và chỉ số. SNS tách thông báo người dùng khỏi cảnh báo vận hành theo hai topic ở [Kiểm thử và giám sát](../5.5-testing-and-monitoring/).

#### Tài liệu tham khảo

[API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [DynamoDB – Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · [DynamoDB – Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) · [Bedrock – Inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html)

---

[Workshop](../) · Tiếp theo → [Điều kiện tiên quyết](../5.2-prerequisites/)
