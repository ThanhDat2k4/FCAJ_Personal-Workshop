---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* **[Đề xuất — cần xác nhận]** Amazon S3 và quyền truy cập đối tượng. Mình muốn hiểu S3 lưu tệp như thế nào và cần cấu hình gì khi dùng bucket để phục vụ website tĩnh.
* Bản ghi nháp ban đầu có nhắc đến bài lưu trữ website tĩnh bằng S3. Mình đưa bài này vào để đối chiếu với buổi thực hành thực tế.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Tạo bucket lab và tải tệp lên dưới hai tiền tố. Kiểm tra object key và Region trên console. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Amazon S3](https://000057.awsfcaj.com/) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Thử liệt kê và tải một đối tượng bằng AWS CLI. Đối chiếu đường dẫn và nội dung với tệp hiển thị trên console. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: AWS CLI](https://000011.awsfcaj.com/) · [Cloud Journey: Amazon S3](https://000057.awsfcaj.com/) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Xem Block Public Access trên bucket riêng tư. So sánh yêu cầu dùng danh tính được cấp quyền với yêu cầu ẩn danh cho cùng một tệp mẫu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Bảo mật S3](https://000069.awsfcaj.com/) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Dùng bucket demo riêng để tìm hiểu static website hosting với tệp `index.html`. Kiểm tra đường dẫn mở trang và các thiết lập bài lab yêu cầu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Amazon S3](https://000057.awsfcaj.com/) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Rà lại các đối tượng và cấu hình còn lại sau lab website. Đối chiếu danh sách tài nguyên sau khi dọn tệp và bucket demo. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Amazon S3](https://000057.awsfcaj.com/) · [Làm rỗng bucket S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html) |

### Kết quả đạt được tuần 2:

* **[Đề xuất — cần xác nhận]** Nhìn vào object key như `images/logo.png`, mình nhận ra `images/` là prefix và có thể dùng prefix đó để tìm các tệp cùng nhóm.
* **[Đề xuất — cần xác nhận]** Mình biết cần xem quyền nào khi đọc đối tượng riêng tư và cần kiểm tra thiết lập nào khi dùng endpoint website tĩnh của S3 để phục vụ trang `index.html` cho khách truy cập ẩn danh.
* **[Đề xuất — cần xác nhận]** Khi kết thúc lab, mình biết cần kiểm tra các đối tượng demo đã được dọn hết chưa, rồi xem bucket thực hành còn xuất hiện trong danh sách hay không.
