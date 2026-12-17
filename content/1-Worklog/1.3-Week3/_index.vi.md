---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* **[Đề xuất — cần xác nhận]** Đọc các lựa chọn khi khởi tạo một máy chủ Linux.
* Xác định điều kiện để kết nối SSH và cách kiểm tra trạng thái máy.
* Phân biệt vòng đời của máy chủ với dữ liệu trên ổ đĩa.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Các đầu việc và nguồn dưới đây là gợi ý để em đối chiếu với lịch thực tế.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Xem cấu hình Amazon Linux trong bài EC2. Tách thông tin thuộc AMI khỏi số vCPU và dung lượng RAM do loại instance quyết định. | 13/07/2026 | 13/07/2026 | [EC2](https://000004.awsfcaj.com/vi/1-introduce/) · [Amazon Linux](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.1-createlinuxinstance/) |
| Thứ Ba | Lần theo các bước chọn subnet, key pair và security group. Ghi ra những thông tin cần có để kết nối từ máy cá nhân qua SSH. | 14/07/2026 | 14/07/2026 | [Amazon Linux](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.1-createlinuxinstance/) · [SSH](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.2-connectlinuxinstance/) |
| Thứ Tư | Đọc trạng thái running cùng các mục status check. Phân loại hai tình huống SSH chờ quá lâu và máy chủ từ chối khóa đăng nhập. | 15/07/2026 | 15/07/2026 | [Status checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html) · [SSH](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.2-connectlinuxinstance/) |
| Thứ Năm | So sánh việc đổi loại instance với tăng dung lượng EBS. Xem dữ liệu và chi phí lưu trữ thay đổi thế nào khi dừng máy dùng EBS. | 16/07/2026 | 16/07/2026 | [Instance type](https://000004.awsfcaj.com/vi/5-amazonec2basic/5.1-changeconfigureec2/) · [EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html) · [Stop & start](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Stop_Start.html) |
| Thứ Sáu | Xem cách tạo snapshot từ một volume và khôi phục thành volume mới. Rà lại các ổ đĩa và bản sao lưu cần kiểm tra khi kết thúc lab. | 17/07/2026 | 17/07/2026 | [EBS snapshots](https://000004.awsfcaj.com/vi/5-amazonec2basic/5.2-createec2snapshot/) · [Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html) |

### Kết quả đạt được tuần 3:

* **[Đề xuất — cần xác nhận]** Em có thể chọn AMI theo hệ điều hành cần dùng, sau đó cân nhắc CPU và RAM riêng khi chọn loại máy.
* Với lỗi SSH timeout, em sẽ kiểm tra đường mạng và nguồn được phép vào cổng 22. Nếu máy đã phản hồi nhưng từ chối khóa, em ưu tiên xem lại tên đăng nhập và private key.
* Em biết dừng máy vẫn giữ lại ổ EBS và chi phí lưu trữ. Khi cần phục hồi dữ liệu từ snapshot, em có thể tạo volume mới để kiểm tra trước khi thay ổ cũ.
