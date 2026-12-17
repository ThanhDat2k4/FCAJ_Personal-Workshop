---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Lần theo quá trình khởi tạo và kết nối đến máy chủ Linux trong VPC.
* Tìm hiểu cách bảo vệ dữ liệu trên EBS và cấp quyền cho ứng dụng đọc S3.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Em xem cấu hình Amazon Linux trong bài EC2. Tách thông tin thuộc AMI khỏi số vCPU và dung lượng RAM do loại instance quyết định. | 27/07/2026 | 27/07/2026 | [EC2](https://000004.awsfcaj.com/vi/1-introduce/) · [Amazon Linux](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.1-createlinuxinstance/) |
| 3 | Em lần theo các bước chọn subnet, key pair và security group. Ghi ra những thông tin cần có để kết nối từ máy cá nhân qua SSH. | 28/07/2026 | 28/07/2026 | [Amazon Linux](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.1-createlinuxinstance/) · [SSH](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.2-connectlinuxinstance/) |
| 4 | Em phân biệt trạng thái running với kết quả kiểm tra sức khỏe EC2. Trước khi thay đổi cấu hình máy, em xem ổ EBS nào vẫn được giữ khi dừng instance. | 29/07/2026 | 29/07/2026 | [EC2 status checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html) · [Stop and start](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Stop_Start.html) · [EC2 configuration](https://000004.awsfcaj.com/vi/5-amazonec2basic/5.1-changeconfigureec2/) |
| 5 | Em xem cách tạo snapshot từ một volume và khôi phục thành volume mới. Rà lại các ổ đĩa và bản sao lưu cần kiểm tra khi kết thúc lab. | 30/07/2026 | 30/07/2026 | [EBS snapshots](https://000004.awsfcaj.com/vi/5-amazonec2basic/5.2-createec2snapshot/) · [Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html) |
| 6 | Theo ví dụ ứng dụng trên EC2 đọc tệp từ S3, em xem cách gắn IAM role vào máy và xác định quyền cần thiết để đọc đúng object. | 31/07/2026 | 31/07/2026 | [IAM role for EC2](https://000048.awsfcaj.com/vi/3-iamroleec2/3.2-useiamrole/) |

### Kết quả đạt được ở tuần 5:

* Em có thể phân biệt lỗi SSH do đường mạng với lỗi xác thực khóa. Nếu kết nối hết thời gian chờ, em sẽ xem route và nguồn được phép vào cổng 22 trước.
* Em biết có thể tạo volume mới từ snapshot để kiểm tra dữ liệu phục hồi. Khi dừng máy, em vẫn cần theo dõi phí lưu trữ EBS.
* Em có thể giải thích cách ứng dụng dùng thông tin xác thực tạm thời từ role thay vì lưu khóa dài hạn trên máy.
