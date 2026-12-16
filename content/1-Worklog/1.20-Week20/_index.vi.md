---
title: "Worklog Tuần 20"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.20. </b> "
---

### Mục tiêu tuần 20:

* **[Đề xuất — cần xác nhận]** Mình muốn đoạn ghi âm tạo được khoản chi sau khi phiên âm, đồng thời có cách nhận biết khi hệ thống vẫn đang xử lý.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Lập bước tải đoạn ghi âm tiếng Việt ngắn. Kiểm tra key mẫu dùng tiền tố `voices/` và tệp phù hợp với loại âm thanh đã chọn. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Tải tệp lên bằng presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Soạn đầu vào cho job phiên âm tiếng Việt theo lô, gồm tên job và nơi lưu đầu ra. Ghi cách tra trạng thái. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Khởi tạo job phiên âm](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) · [Ngôn ngữ Amazon Transcribe hỗ trợ](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Soạn rule EventBridge cho job Transcribe hoàn tất. Đối chiếu kết quả khớp dự kiến giữa sự kiện hoàn tất và sự kiện thất bại. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Sự kiện Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/monitoring-events.html) · [Mẫu sự kiện EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Lần theo mã job mẫu đến JSON phiên âm và log xử lý. Xác định bước dừng kiểm tra nếu job không sinh bản phiên âm. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Khởi tạo job phiên âm](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) · [Log Lambda trên CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Chuẩn bị đoạn ghi âm có hai khoản chi. Đối chiếu bản phiên âm dự kiến, số khoản và tổng tiền với các bản ghi cuối. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [API Converse của Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) · [Điều kiện khóa DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |

### Kết quả đạt được tuần 20:

* **[Đề xuất — cần xác nhận]** Mình biết cách lần theo tệp từ tiền tố `voices/` đến job Transcribe và nối job hoàn tất với bản phiên âm của nó.
* **[Đề xuất — cần xác nhận]** Mình mô tả được cách so bản phiên âm với đoạn ghi âm gốc và kiểm tra số khoản chi được tạo ra có đúng không.
