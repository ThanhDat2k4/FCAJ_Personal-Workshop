---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* **[Đề xuất — cần xác nhận]** Chia dải địa chỉ thành các subnet không chồng lấn.
* Đọc bảng định tuyến theo địa chỉ đích.
* Tìm điểm chặn kết nối trên đường tới EC2.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Các đầu việc và nguồn dưới đây là gợi ý để em đối chiếu với lịch thực tế.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Dùng VPC mẫu 10.0.0.0/16 để chia hai subnet 10.0.1.0/24 và 10.0.2.0/24. Xác định Availability Zone cho từng subnet trên sơ đồ. | 20/07/2026 | 20/07/2026 | [Subnets](https://000003.awsfcaj.com/vi/1-introduce/1.1-subnets/) · [VPC Resource Map](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.3-vpc-resource-map/) |
| Thứ Ba | So sánh tuyến local với tuyến mặc định 0.0.0.0/0. Lần theo đường đi của gói tin khi đích là máy cùng VPC và khi đích nằm ngoài Internet. | 21/07/2026 | 21/07/2026 | [Route tables](https://000003.awsfcaj.com/vi/1-introduce/1.2-routetable/) · [Internet gateway](https://000003.awsfcaj.com/vi/1-introduce/1.3-internetgateway/) |
| Thứ Tư | Đặt máy chủ ứng dụng trong private subnet trên sơ đồ. Tìm cách để máy tải bản cập nhật qua public NAT gateway mà không cần địa chỉ IPv4 công khai riêng. | 22/07/2026 | 22/07/2026 | [NAT gateway](https://000003.awsfcaj.com/vi/1-introduce/1.4-natgateway/) · [Internet gateway](https://000003.awsfcaj.com/vi/1-introduce/1.3-internetgateway/) |
| Thứ Năm | Đối chiếu quy tắc vào và ra của security group với network ACL. Dùng một kết nối HTTPS để xem lưu lượng phản hồi đi qua hai lớp này thế nào. | 23/07/2026 | 23/07/2026 | [Security groups](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.1-securitygroup/) · [Network ACLs](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.2-networkacls/) |
| Thứ Sáu | Quay lại tình huống SSH timeout của tuần trước. Dùng sơ đồ tài nguyên để khoanh vùng tuyến bị thiếu và xem Reachability Analyzer có thể kiểm tra được phần nào. | 24/07/2026 | 24/07/2026 | [VPC Resource Map](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.3-vpc-resource-map/) · [Reachability Analyzer](https://000003.awsfcaj.com/vi/4-createec2server/4.4-createreachabilityanalyzer/) |

### Kết quả đạt được tuần 4:

* **[Đề xuất — cần xác nhận]** Em dựa vào bảng định tuyến gắn với subnet để nhận biết đường ra Internet. Tên subnet đôi khi không phản ánh đúng cấu hình.
* Để truy cập trực tiếp EC2 từ Internet qua IPv4, em còn phải kiểm tra địa chỉ công khai và quy tắc cho phép kết nối từ đúng nguồn.
* Em biết security group tự cho phép lưu lượng phản hồi của kết nối hợp lệ. Với network ACL, em cần xét riêng cả chiều đi lẫn chiều về.
