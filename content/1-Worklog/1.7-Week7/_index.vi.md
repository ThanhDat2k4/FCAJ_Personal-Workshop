---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Xác định cách ứng dụng kết nối đến cơ sở dữ liệu và cách phục hồi dữ liệu.
* So sánh cách chuẩn bị hạ tầng cho một trang WordPress nhỏ trên Lightsail với mô hình EC2 và RDS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Em so sánh tự cài hệ quản trị cơ sở dữ liệu trên EC2 với dùng RDS. Liệt kê những lựa chọn vẫn thuộc về người vận hành ứng dụng, từ engine đến thời gian giữ bản sao lưu. | 10/08/2026 | 10/08/2026 | [RDS](https://000005.awsfcaj.com/vi/1-introduce/) · [RDS backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html) |
| 3 | Em xem cách chọn các subnet cho DB subnet group và đối chiếu với lựa chọn VPC khi tạo RDS instance. | 11/08/2026 | 11/08/2026 | [DB subnet group](https://000005.awsfcaj.com/vi/2-prerequiste/2.3-create-rds-subnet-group/) · [Create RDS](https://000005.awsfcaj.com/vi/3-create-rds/) |
| 4 | Em xem cách ứng dụng trên EC2 sử dụng endpoint. Xét riêng hai lỗi kết nối hết thời gian chờ và đăng nhập sai mật khẩu để chọn bước kiểm tra đầu tiên. | 12/08/2026 | 12/08/2026 | [EC2 & RDS](https://000005.awsfcaj.com/vi/5-deploy-app/) · [DB instance](https://000005.awsfcaj.com/vi/3-create-rds/) |
| 5 | Em so sánh khôi phục về thời điểm trước khi xóa nhầm dữ liệu với chuyển sang máy dự phòng khi hạ tầng lỗi. Xem khi nào cần giữ snapshot cuối cùng của lab. | 13/08/2026 | 13/08/2026 | [Backup & restore](https://000005.awsfcaj.com/vi/6-backup/) · [Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html) · [RDS cleanup](https://000005.awsfcaj.com/vi/7-cleanup/) |
| 6 | Với ví dụ WordPress trên Lightsail, em xem cách chọn cấu hình máy và gắn IP tĩnh. Em ghi lại những bước tương ứng cần tự chuẩn bị khi dùng EC2 và RDS. | 14/08/2026 | 14/08/2026 | [Lightsail WordPress](https://000045.awsfcaj.com/vi/2-wordpress-instance/2.1-deploy-instance/) · [Static IP](https://000045.awsfcaj.com/vi/2-wordpress-instance/2.2-static-ip/) |

### Kết quả đạt được ở tuần 7:

* Khi ứng dụng không kết nối được RDS, em biết kiểm tra endpoint, cổng và security group. Nếu máy chủ báo sai mật khẩu, em chuyển sang kiểm tra thông tin đăng nhập.
* Em phân biệt được dự phòng Multi-AZ với khôi phục dữ liệu đã xóa. Khi cân nhắc Lightsail cho một trang nhỏ, em biết xem cấu hình máy và nhu cầu giữ địa chỉ IP ổn định.
