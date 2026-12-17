---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* **[Đề xuất — cần xác nhận]** Phân chia trách nhiệm vận hành cơ sở dữ liệu giữa AWS và người dùng.
* Tìm đường kết nối từ máy chủ web tới cơ sở dữ liệu riêng tư.
* Chọn cách xử lý cho sự cố hạ tầng và lỗi dữ liệu.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Các đầu việc và nguồn dưới đây là gợi ý để em đối chiếu với lịch thực tế.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | So sánh tự cài hệ quản trị cơ sở dữ liệu trên EC2 với dùng RDS. Liệt kê những lựa chọn vẫn thuộc về người vận hành ứng dụng, từ engine đến thời gian giữ bản sao lưu. | 10/08/2026 | 10/08/2026 | [RDS](https://000005.awsfcaj.com/vi/1-introduce/) · [RDS backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html) |
| Thứ Ba | Đọc sơ đồ mạng của bài lab và xác định các subnet trong DB subnet group. Xem RDS có thể đặt máy chủ cơ sở dữ liệu ở những vùng sẵn sàng nào. | 11/08/2026 | 11/08/2026 | [DB subnet group](https://000005.awsfcaj.com/vi/2-prerequiste/2.3-create-rds-subnet-group/) |
| Thứ Tư | Lần theo các bước chọn cấu hình DB instance. Tách tên cơ sở dữ liệu, endpoint và cổng để chuẩn bị thông tin cho ứng dụng. | 12/08/2026 | 12/08/2026 | [DB instance](https://000005.awsfcaj.com/vi/3-create-rds/) |
| Thứ Năm | Xem cách ứng dụng trên EC2 sử dụng endpoint. Xét riêng hai lỗi kết nối hết thời gian chờ và đăng nhập sai mật khẩu để chọn bước kiểm tra đầu tiên. | 13/08/2026 | 13/08/2026 | [EC2 & RDS](https://000005.awsfcaj.com/vi/5-deploy-app/) · [DB instance](https://000005.awsfcaj.com/vi/3-create-rds/) |
| Thứ Sáu | So sánh khôi phục về thời điểm trước khi xóa nhầm dữ liệu với chuyển sang máy dự phòng khi hạ tầng lỗi. Xem khi nào cần giữ snapshot cuối cùng của lab. | 14/08/2026 | 14/08/2026 | [Backup & restore](https://000005.awsfcaj.com/vi/6-backup/) · [Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html) · [RDS cleanup](https://000005.awsfcaj.com/vi/7-cleanup/) |

### Kết quả đạt được tuần 7:

* **[Đề xuất — cần xác nhận]** Em có thể giải thích vì sao ứng dụng trên EC2 truy cập được RDS qua mạng riêng mà cơ sở dữ liệu không cần mở cổng cho toàn Internet.
* Khi kết nối hết thời gian chờ, em sẽ kiểm tra endpoint, cổng và security group. Nếu hệ quản trị đã báo sai mật khẩu, em sẽ chuyển sang kiểm tra thông tin đăng nhập.
* Em sẽ dùng Multi-AZ để dự phòng sự cố máy chủ. Với lỗi xóa nhầm dữ liệu, em cần tìm thời điểm có thể phục hồi trước khi thao tác đó diễn ra.
