---
title: "Worklog Tuần 19"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.19. </b> "
---

### Mục tiêu tuần 19:

* **[Đề xuất — cần xác nhận]** Mình muốn kiểm tra hóa đơn ở từng bước, từ lúc tải ảnh lên đến khi có bản ghi chi tiêu.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Phác thảo cách route tải tệp trả URL cho người dùng đã xác thực. Kiểm tra key dự kiến bắt đầu bằng `receipts/` và gắn với đúng người dùng. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Presigned URL của Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Lập bước thử tải ảnh mẫu và xác định thông báo S3 cần kích hoạt hàm xử lý hóa đơn. Đối chiếu object key với thông báo. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Tải tệp lên bằng presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) · [Thông báo sự kiện S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Chọn hóa đơn rõ chữ, đánh dấu tên cửa hàng, tổng tiền và các dòng mặt hàng trên ảnh. Dùng chúng để đối chiếu đầu ra dự kiến của `AnalyzeExpense`. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Phân tích hóa đơn bằng Textract](https://docs.aws.amazon.com/textract/latest/dg/analyzing-document-expense.html) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Chuẩn bị hóa đơn có số tiền như `150.000đ` và hóa đơn thứ hai thiếu tổng tiền. Ghi giá trị sau chuẩn hóa và cách xử lý dự kiến cho từng ca. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Phân tích hóa đơn bằng Textract](https://docs.aws.amazon.com/textract/latest/dg/analyzing-document-expense.html) · [API Converse của Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Viết bước kiểm tra từ hóa đơn đọc được đến bản ghi chi tiêu. So sánh số tiền, danh mục và nguồn nhập với giá trị dự kiến. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Điều kiện khóa DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · Đặc tả FinMate AI, v4 |

### Kết quả đạt được tuần 19:

* **[Đề xuất — cần xác nhận]** Mình giải thích được cách URL tải tệp, object key và thông báo S3 nối ảnh hóa đơn với hàm xử lý.
* **[Đề xuất — cần xác nhận]** Mình biết chọn trường để so lại với ảnh hóa đơn và xác định cách xử lý khi thiếu trường quan trọng.
