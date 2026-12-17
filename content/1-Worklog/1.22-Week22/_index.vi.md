---
title: "Worklog Tuần 22"
date: 2024-01-01
weight: 12
chapter: false
pre: " <b> 1.22. </b> "
---

### Mục tiêu tuần 22:

* Phân biệt thông báo trong ứng dụng với email.
* Chọn hồ sơ đủ điều kiện nhận nhắc ngày hoặc báo cáo tuần.
* Kiểm tra trường hợp gửi lặp và cập nhật đồng thời.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Lịch phân bổ công việc theo ngày cần đối chiếu lại.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Xem cách cập nhật trạng thái đã đọc của thông báo trong DynamoDB. Theo dõi hai cờ ngưỡng 80% và 100% khi chi tiêu giảm rồi tăng trở lại. | 23/11/2026 | 23/11/2026 | [DynamoDB – Update expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.UpdateExpressions.html) · [DynamoDB – Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Thứ Ba | Ghép MessageAttributes.userId với bộ lọc của đăng ký SNS. Tách topic gửi cho người dùng khỏi topic báo lỗi cho quản trị viên. | 24/11/2026 | 24/11/2026 | [SNS – Filter policies](https://docs.aws.amazon.com/sns/latest/dg/sns-subscription-filter-policies.html) · [SNS – Message filtering](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html) |
| Thứ Tư | Phác luồng báo cáo 20:00 Chủ nhật theo giờ Việt Nam. Từ hồ sơ trên GSI1, xác định kỳ so sánh, phần Python tính và phần Bedrock viết nhận xét. | 25/11/2026 | 25/11/2026 | [Scheduler – Cron](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) · [DynamoDB – Sparse indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-indexes-general-sparse-indexes.html) · [Bedrock – Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Thứ Năm | Đọc thiết kế GSI2 cho lịch 21:00 mỗi ngày. Xét người đã có khoản thu, người vừa tắt nhắc và trường hợp cùng một ngày có hai lần kích hoạt. | 26/11/2026 | 26/11/2026 | [Scheduler – Cron](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) · [DynamoDB – Sparse indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-indexes-general-sparse-indexes.html) · [DynamoDB – TransactWriteItems](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html) |
| Thứ Sáu | Rà các ca pytest dùng moto và mock cho phiên bản cũ, xác nhận lặp và lỗi SNS sau khi ghi dữ liệu. Lập danh sách bước còn phải kiểm tra trên AWS. | 27/11/2026 | 27/11/2026 | [Lambda – Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) · [Moto – Mock AWS](https://docs.getmoto.org/en/latest/docs/getting_started.html) · [pytest – monkeypatch](https://docs.pytest.org/en/stable/how-to/monkeypatch.html) |

### Kết quả đạt được tuần 22:

* Em dùng REPORT theo tuần và REMINDER theo ngày để nhận biết kỳ đã xử lý. Với nhắc ngày, một khoản thu cũng đủ để bỏ qua lời nhắc.
* Em nhận ra thông báo có thể đã xuất hiện trong ứng dụng dù SNS gửi lỗi sau đó. Vì vậy em sẽ kiểm tra riêng từng kênh.
* Ca giả lập giúp em kiểm tra điều kiện chống trùng và lọc người nhận. Muốn xác nhận thư đến, em vẫn cần kiểm tra hộp thư thật.
