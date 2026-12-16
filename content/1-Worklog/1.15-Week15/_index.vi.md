---
title: "Worklog Tuần 15"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.15. </b> "
---

### Mục tiêu tuần 15:

* **[Đề xuất — cần xác nhận]** Mình muốn chuyển bản kiến trúc thành template hạ tầng mà người thực hành có thể đọc và kiểm tra.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Đối chiếu Lambda, API Gateway, bucket lưu tệp và DynamoDB với các khai báo trong template. Rà cách các tài nguyên tham chiếu nhau. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Cấu trúc template CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Liệt kê dịch vụ từng hàm xử lý cần gọi. Lập bảng quyền, ghi thao tác và tài nguyên đích của mỗi role. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Thực hành bảo mật IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · Đặc tả FinMate AI, v4 |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Soạn bước kiểm tra template SAM, ghi tệp và thông báo người thực hành cần xem. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Kiểm tra template SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Phác thảo quy trình triển khai stack có hướng dẫn. Xác định nơi xem sự kiện khi tạo stack lỗi và đầu ra cần ghi nếu thành công. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Triển khai bằng SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html) · [Cấu trúc template CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Đối chiếu API endpoint, các mã định danh Cognito và tên bucket với những bước workshop sử dụng chúng. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Triển khai bằng SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html) · Đặc tả FinMate AI, v4 |

### Kết quả đạt được tuần 15:

* **[Đề xuất — cần xác nhận]** Mình biết cách đối chiếu tài nguyên trong thiết kế với khai báo SAM hoặc CloudFormation và chọn đầu ra cần cho các bước sau.
* **[Đề xuất — cần xác nhận]** Mình có thể rà role của Lambda theo thao tác, tài nguyên hàm cần dùng và chỉ ra nơi kiểm tra trạng thái stack khi triển khai.
