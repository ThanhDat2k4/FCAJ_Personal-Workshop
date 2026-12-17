---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Tìm nguyên nhân khi ứng dụng phản hồi chậm bằng cách đối chiếu chỉ số với nhật ký.
* Lần theo đường đi của một cảnh báo và phân biệt hai chiều truy vấn DNS giữa VPC và mạng nội bộ.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Em tìm CPUUtilization của một EC2 theo InstanceId. So sánh giá trị trung bình và cực đại trong cùng khoảng thời gian để nhận diện đợt tăng tải ngắn. | 24/08/2026 | 24/08/2026 | [Metrics](https://000008.awsfcaj.com/vi/3-cloud-watch-metric/3.1-view-metrics/) |
| 3 | Em đọc truy vấn mẫu trong Logs Insights. Chọn khoảng thời gian quanh một lỗi và sắp xếp các dòng log để xem diễn biến trước khi lỗi xuất hiện. | 25/08/2026 | 25/08/2026 | [Logs Insights](https://000008.awsfcaj.com/vi/4-cloud-watch-logs/4.2-logs-insights/) |
| 4 | Em xem cách bài CloudWatch đặt alarm theo số lỗi ứng dụng. Thử thay bằng ví dụ CPU trung bình vượt 80% trong hai kỳ liên tiếp và xác định khi nào alarm đổi trạng thái. | 26/08/2026 | 26/08/2026 | [Alarms](https://000008.awsfcaj.com/vi/5-cloud-watch-alarm/) · [Metrics](https://000008.awsfcaj.com/vi/3-cloud-watch-metric/3.1-view-metrics/) |
| 5 | Em theo dõi quy trình đăng ký email với SNS và bước xác nhận trong hộp thư. Phân biệt thư xác nhận với thông báo được gửi khi alarm chuyển trạng thái. | 27/08/2026 | 27/08/2026 | [SNS subscriptions](https://000077.awsfcaj.com/vi/3-simplesubpub/3.1-subscribe/) · [SNS email](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) · [Alarms](https://000008.awsfcaj.com/vi/5-cloud-watch-alarm/) |
| 6 | Em vẽ hai mũi tên trên sơ đồ mạng, một từ văn phòng đến VPC và một theo chiều ngược lại. Với mỗi truy vấn DNS, em xác định endpoint nào của Route 53 Resolver cần dùng. | 28/08/2026 | 28/08/2026 | [Inbound endpoint](https://000010.awsfcaj.com/vi/5-setuphyriddns/5.3-createie/) · [Outbound endpoint](https://000010.awsfcaj.com/vi/5-setuphyriddns/5.1-createoe/) |

### Kết quả đạt được ở tuần 9:

* Khi thấy CPU tăng đột ngột, em biết chọn đúng máy và khoảng thời gian để đối chiếu với log. Một điểm tăng cao chưa chắc khiến alarm đổi trạng thái vì còn tùy số kỳ vượt ngưỡng.
* Em phân biệt được email xác nhận đăng ký SNS với email cảnh báo. Để kiểm tra việc gửi, em cần xem cả lịch sử alarm và hộp thư.
* Em chọn inbound endpoint khi mạng văn phòng cần hỏi DNS trong VPC và outbound endpoint khi chuyển tiếp truy vấn từ VPC về văn phòng.
