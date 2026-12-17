---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* **[Đề xuất — cần xác nhận]** Theo dõi yêu cầu từ trình duyệt tới một máy chủ ứng dụng.
* Đọc cấu hình kiểm tra tình trạng ứng dụng.
* So sánh điều chỉnh số máy thủ công và tự động.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Các đầu việc và nguồn dưới đây là gợi ý để em đối chiếu với lịch thực tế.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Phác lại sơ đồ ứng dụng FCAJ Management. Xác định vị trí của Application Load Balancer và các máy EC2 ở từng Availability Zone. | 03/08/2026 | 03/08/2026 | [FCAJ Management](https://000006.awsfcaj.com/vi/1-introduction/) · [ALB](https://000006.awsfcaj.com/vi/4-setup-load-balancer/4.2-create-load-balancer/) |
| Thứ Ba | Xem các trường trong Launch Template. Chọn những thông tin cần giữ nhất quán để máy mới chạy cùng phiên bản ứng dụng với máy ban đầu. | 04/08/2026 | 04/08/2026 | [Launch template](https://000006.awsfcaj.com/vi/3-create-launch-template/) |
| Thứ Tư | Lần theo listener tới target group. So sánh cổng nhận yêu cầu của load balancer với cổng ứng dụng đang lắng nghe. | 05/08/2026 | 05/08/2026 | [Target group](https://000006.awsfcaj.com/vi/4-setup-load-balancer/4.1-create-target-group/) · [ALB](https://000006.awsfcaj.com/vi/4-setup-load-balancer/4.2-create-load-balancer/) |
| Thứ Năm | Đọc đường dẫn, mã phản hồi và ngưỡng của health check. Xét trường hợp EC2 vẫn chạy nhưng trang kiểm tra trả về mã 404. | 06/08/2026 | 06/08/2026 | [Health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html) · [Target group](https://000006.awsfcaj.com/vi/4-setup-load-balancer/4.1-create-target-group/) |
| Thứ Sáu | Đặt ví dụ nhóm có tối thiểu một máy, mong muốn hai máy và tối đa bốn máy. Theo dõi cách chính sách phản ứng khi tải tăng rồi giảm và xem thứ tự dọn tài nguyên. | 07/08/2026 | 07/08/2026 | [Auto Scaling group](https://000006.awsfcaj.com/vi/6-create-auto-scaling-group/) · [Dynamic scaling](https://000006.awsfcaj.com/vi/7-test-solutions/7.3-test-dynamic-scaling-solution/) · [Cleanup](https://000006.awsfcaj.com/vi/8-cleanup/) |

### Kết quả đạt được tuần 6:

* **[Đề xuất — cần xác nhận]** Em phân biệt được việc chọn máy để chuyển tiếp từng yêu cầu với việc điều chỉnh số máy phục vụ. ALB và Auto Scaling Group đảm nhiệm hai việc này riêng biệt.
* Nếu một target liên tục bị đánh dấu unhealthy, em sẽ thử đối chiếu đường dẫn và mã HTTP mong đợi trước khi nghĩ tới việc tăng số máy.
* Với giới hạn bốn máy trong ví dụ, em biết nhóm sẽ không tự tăng lên năm máy dù tải vẫn cao. Đây là lúc cần xem lại giới hạn và khả năng xử lý của từng máy.
