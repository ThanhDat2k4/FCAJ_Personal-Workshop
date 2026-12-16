---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* **[Đề xuất — cần xác nhận]** IAM role, CloudWatch và thông báo. Mình muốn hiểu ứng dụng lấy quyền truy cập AWS ra sao và cách dùng chỉ số của EC2 để tạo cảnh báo có thể theo dõi.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Xem instance profile của EC2 và IAM role đi kèm. Thử một thao tác đọc được phép với tài nguyên lab và ghi lại role thực hiện. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: IAM role](https://000048.awsfcaj.com/) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Mở chỉ số `CPUUtilization` của instance lab và so sánh hai chu kỳ trên biểu đồ. Kiểm tra biểu đồ đang lấy dữ liệu đúng instance. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: CloudWatch](https://000008.awsfcaj.com/) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Thiết lập thử alarm cho chỉ số CPU. Xem ngưỡng, số chu kỳ đánh giá và cách xử lý dữ liệu thiếu ảnh hưởng đến trạng thái ra sao. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: CloudWatch](https://000008.awsfcaj.com/) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Chuẩn bị đăng ký nhận email qua SNS cho alarm. Kiểm tra bước xác nhận đăng ký và việc nhận email thử thành hai bước riêng. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Đăng ký email qua SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) · [Cloud Journey: CloudWatch](https://000008.awsfcaj.com/) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Đọc lịch sử alarm cùng biểu đồ chỉ số. Đối chiếu thời điểm trạng thái thay đổi và hành động CloudWatch ghi nhận. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: CloudWatch](https://000008.awsfcaj.com/) |

### Kết quả đạt được tuần 4:

* **[Đề xuất — cần xác nhận]** Mình giải thích được cách ứng dụng trên EC2 lấy thông tin xác thực tạm thời từ IAM role gắn qua instance profile. Khi ứng dụng bị từ chối truy cập, mình biết cần xem policy của role.
* **[Đề xuất — cần xác nhận]** Mình có thể đọc biểu đồ `CPUUtilization` của một EC2 instance và giải thích cách CloudWatch dùng ngưỡng, các chu kỳ đánh giá và cách xử lý dữ liệu thiếu để xác định alarm có chuyển sang trạng thái `ALARM` hay không.
* **[Đề xuất — cần xác nhận]** Khi lần theo một cảnh báo, mình biết cần kiểm tra đăng ký SNS đã được xác nhận chưa, CloudWatch đã ghi nhận hành động của alarm chưa và email đã đến hộp thư chưa.
