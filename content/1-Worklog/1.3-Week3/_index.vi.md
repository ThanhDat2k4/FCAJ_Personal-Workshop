---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* **[Đề xuất — cần xác nhận]** Mạng VPC và Amazon EC2. Mình muốn lần theo đường kết nối đến EC2 để hiểu bảng định tuyến của subnet và security group ảnh hưởng thế nào đến việc truy cập.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Phác thảo VPC thực hành có subnet công khai và riêng tư, ghi lại các dải CIDR rồi kiểm tra xem có bị chồng lấn không. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Amazon VPC](https://000003.awsfcaj.com/) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Xem bảng định tuyến của subnet công khai và lần theo tuyến qua internet gateway. Kiểm tra subnet nào gắn với bảng định tuyến nào. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Amazon VPC](https://000003.awsfcaj.com/) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Xem lại AMI, loại instance và ổ lưu trữ trước khi tạo EC2 trong lab. Dùng status checks để xác định khi nào máy sẵn sàng. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Amazon EC2](https://000004.awsfcaj.com/) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Đối chiếu tác động của security group đến việc truy cập EC2. Ghi lại nguồn được phép trong inbound rule và kết quả kết nối từ nguồn đó. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Amazon EC2](https://000004.awsfcaj.com/) · [Cloud Journey: Amazon VPC](https://000003.awsfcaj.com/) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Xem thứ tự dọn instance và tài nguyên mạng. Kiểm tra còn ổ đĩa hoặc địa chỉ IP công cộng nào được cấp riêng cho lab hay không. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Amazon EC2](https://000004.awsfcaj.com/) · [Cloud Journey: Amazon VPC](https://000003.awsfcaj.com/) |

### Kết quả đạt được tuần 3:

* **[Đề xuất — cần xác nhận]** Mình giải thích được vì sao tuyến qua internet gateway làm cho một subnet trở thành subnet công khai, và vì sao EC2 trong subnet đó vẫn cần inbound rule cho phép đúng cổng và nguồn kết nối.
* **[Đề xuất — cần xác nhận]** Nếu kết nối trực tiếp từ Internet đến EC2 không được, mình biết cách khoanh vùng nguyên nhân. Mình sẽ xem status checks rồi kiểm tra địa chỉ công khai của instance, tuyến từ subnet qua internet gateway và inbound rule.
