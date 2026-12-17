---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* **[Đề xuất — cần xác nhận]** Chọn chỉ số phù hợp với vấn đề cần quan sát.
* Theo dõi cảnh báo từ CloudWatch tới người nhận qua SNS.
* Phân biệt lọc sự kiện, phát thông báo và xếp hàng xử lý.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Các đầu việc và nguồn dưới đây là gợi ý để em đối chiếu với lịch thực tế.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Tìm CPUUtilization của một EC2 theo InstanceId. So sánh giá trị trung bình và cực đại trong cùng khoảng thời gian để nhận diện đợt tăng tải ngắn. | 07/09/2026 | 07/09/2026 | [Metrics](https://000008.awsfcaj.com/vi/3-cloud-watch-metric/3.1-view-metrics/) |
| Thứ Ba | Đọc truy vấn mẫu trong Logs Insights. Chọn khoảng thời gian quanh một lỗi và sắp xếp các dòng log để xem diễn biến trước khi lỗi xuất hiện. | 08/09/2026 | 08/09/2026 | [Logs Insights](https://000008.awsfcaj.com/vi/4-cloud-watch-logs/4.2-logs-insights/) |
| Thứ Tư | Xem cách bài CloudWatch đặt alarm theo số lỗi ứng dụng. Thử thay bằng ví dụ CPU trung bình vượt 80% trong hai kỳ liên tiếp và xác định khi nào alarm đổi trạng thái. | 09/09/2026 | 09/09/2026 | [Alarms](https://000008.awsfcaj.com/vi/5-cloud-watch-alarm/) · [Metrics](https://000008.awsfcaj.com/vi/3-cloud-watch-metric/3.1-view-metrics/) |
| Thứ Năm | Theo dõi quy trình đăng ký email với SNS và bước xác nhận trong hộp thư. Phân biệt thư xác nhận với thông báo được gửi khi alarm chuyển trạng thái. | 10/09/2026 | 10/09/2026 | [SNS subscriptions](https://000077.awsfcaj.com/vi/3-simplesubpub/3.1-subscribe/) · [SNS email](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) · [Alarms](https://000008.awsfcaj.com/vi/5-cloud-watch-alarm/) |
| Thứ Sáu | Đọc mẫu lọc sự kiện theo source và detail-type của EventBridge. So sánh cách chọn sự kiện với ví dụ SNS chuyển một đơn hàng tới nhiều hàng đợi SQS. | 11/09/2026 | 11/09/2026 | [EventBridge patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) · [SNS fan-out](https://000077.awsfcaj.com/vi/3-simplesubpub/3.2-order-fanout/) |

### Kết quả đạt được tuần 11:

* **[Đề xuất — cần xác nhận]** Em sẽ dùng biểu đồ để chọn khoảng thời gian bất thường rồi mới mở log. Cách này giúp em thu hẹp số dòng cần đọc khi tìm lỗi.
* Với điều kiện hai kỳ liên tiếp trong ví dụ, em biết một lần CPU tăng vọt chưa đủ kích hoạt cảnh báo nếu mức trung bình kỳ sau đã giảm dưới ngưỡng.
* Em có thể kiểm tra riêng trạng thái alarm, trạng thái đăng ký SNS và thư thực tế trong hộp thư. Xác nhận đăng ký chỉ hoàn tất bước đăng ký nhận tin.
* Em có thể dùng EventBridge để chọn sự kiện theo nội dung, SNS để gửi cho nhiều bên và SQS để từng bên xử lý theo tốc độ riêng.
