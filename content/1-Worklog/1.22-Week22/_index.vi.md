---
title: "Worklog Tuần 22"
date: 2024-01-01
weight: 12
chapter: false
pre: " <b> 1.22. </b> "
---

### Mục tiêu tuần 22:

* **[Đề xuất — cần xác nhận]** Mình muốn luồng cảnh báo theo ngưỡng và luồng tổng kết theo lịch có cách kiểm tra riêng.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Chuẩn bị ca dưới, đúng và trên ngưỡng 80% và 100%. Ghi thông báo nào cần phát ở từng ngưỡng. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Đăng ký email qua SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Thêm giao dịch sau khi đã chạm ngưỡng. Xác định cách kiểm tra cờ cảnh báo đã lưu và phát hiện email gửi lặp. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Biểu thức điều kiện DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Soạn cách kiểm tra từ xác nhận đăng ký đến log gửi của Lambda và email đến hộp thư. Ghi kết quả từng bước riêng. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Đăng ký email qua SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) · [Log Lambda trên CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Rà lịch 20:00 Chủ Nhật tại `Asia/Ho_Chi_Minh`. Đối chiếu biểu thức cron và múi giờ với lượt chạy kế tiếp dự kiến. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Các loại lịch của EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) · Đặc tả FinMate AI, v4 |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Chuẩn bị dữ liệu chi tiêu mẫu bảy ngày và tính tổng dự kiến. Đối chiếu nội dung báo cáo và email với cùng bộ số liệu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Điều kiện khóa DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · [API Converse của Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) · [Đăng ký email qua SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) |

### Kết quả đạt được tuần 22:

* **[Đề xuất — cần xác nhận]** Mình có thể đặt ca thử cho ngưỡng 80% và 100%, gồm giao dịch tiếp theo để kiểm tra cảnh báo có gửi lặp hay không.
* **[Đề xuất — cần xác nhận]** Mình biết cách lần theo báo cáo từ lượt gọi theo lịch, qua dữ liệu bảy ngày đến email SNS dự kiến.
