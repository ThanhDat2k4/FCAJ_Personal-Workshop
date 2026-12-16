---
title: "Worklog Tuần 23"
date: 2024-01-01
weight: 13
chapter: false
pre: " <b> 1.23. </b> "
---

### Mục tiêu tuần 23:

* **[Đề xuất — cần xác nhận]** Mình muốn mỗi ca thử nêu được ứng dụng cần làm gì và phải xem ở đâu để kiểm tra.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Viết ca thử xuyên suốt cho văn bản, hóa đơn và giọng nói. Ghi phản hồi API hoặc trạng thái job dự kiến cùng bản ghi chi tiêu tương ứng. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Log Lambda trên CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Thêm ca hóa đơn thiếu tổng tiền và job phiên âm thất bại. Ghi người dùng sẽ thấy gì và khi nào hệ thống không được lưu khoản chi. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Phân tích hóa đơn bằng Textract](https://docs.aws.amazon.com/textract/latest/dg/analyzing-document-expense.html) · [Sự kiện Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/monitoring-events.html) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Đối chiếu bản ghi DynamoDB và tổng dashboard dự kiến của cùng người dùng thử. Thêm dữ liệu người thứ hai để kiểm tra tách dữ liệu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Điều kiện khóa DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · Đặc tả FinMate AI, v4 |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Lập bước kiểm tra một cảnh báo theo ngưỡng và một báo cáo theo lịch. Ghi riêng log của hàm, kết quả gửi thông báo và email nhận được. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Đăng ký email qua SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) · [Log Lambda trên CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Soạn mẫu ghi ca thử gồm đầu vào, kết quả mong đợi, kết quả thực tế và minh chứng. Dùng thời điểm và mã lượt gọi để tìm log liên quan. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Log Lambda trên CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) · [Chỉ số Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) |

### Kết quả đạt được tuần 23:

* **[Đề xuất — cần xác nhận]** Mình biết đặt kết quả dự kiến ở API, cơ sở dữ liệu và dashboard cho ba luồng nhập, đồng thời ghi riêng trạng thái của ca chưa chạy.
* **[Đề xuất — cần xác nhận]** Mình biết dùng mã yêu cầu hoặc mã job để tìm log Lambda liên quan và kiểm tra kết quả khác dự kiến.
