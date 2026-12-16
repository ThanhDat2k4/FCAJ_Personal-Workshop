---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* **[Đề xuất — cần xác nhận]** Mình muốn lần theo sự kiện từ dịch vụ phát sự kiện đến thành phần xử lý.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Đọc ví dụ Cloud Journey, xác định nơi phát sự kiện, rule và đích xử lý. Phác thảo đường đi của dữ liệu giữa các thành phần. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey — kiến trúc hướng sự kiện](https://000054.awsfcaj.com/) · [Quy tắc EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Tách sự kiện mẫu thành nguồn, loại chi tiết và các trường dữ liệu chi tiết. Chọn các trường cần để khớp một trạng thái. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Mẫu sự kiện EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** So sánh hai sự kiện cùng nguồn nhưng khác trạng thái. Dự đoán sự kiện nào được rule mẫu chuyển tiếp. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Mẫu sự kiện EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) · [Quy tắc EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Xác định đích nhận sự kiện khớp rule. Ghi dòng log cần tìm để biết hàm Lambda đích đã nhận sự kiện. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Quy tắc EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html) · [Log Lambda trên CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** So sánh rule kích hoạt theo sự kiện với lịch kích hoạt theo thời gian. Gắn mỗi loại với một ví dụ và điều kiện kích hoạt dự kiến. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Quy tắc EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html) · [Các loại lịch của EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) |

### Kết quả đạt được tuần 9:

* **[Đề xuất — cần xác nhận]** Mình đọc được mẫu sự kiện và có thể dự đoán các ví dụ khác nhau về nguồn, loại hoặc trạng thái có khớp hay không.
* **[Đề xuất — cần xác nhận]** Mình giải thích được khi nào dùng quy tắc phản ứng với sự kiện và khi nào dùng lịch để gọi đích vào thời điểm đã chọn.
