---
title: "Worklog Tuần 14"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.14. </b> "
---

### Mục tiêu tuần 14:

* **[Đề xuất — cần xác nhận]** Mình muốn giải thích cách các dịch vụ kết nối với nhau và những gì người đọc cần chuẩn bị trước khi bắt đầu lab.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Vẽ sơ đồ AWS và đánh dấu đường đi của yêu cầu, tệp và sự kiện chạy nền. Rà xem mỗi mũi tên có biểu diễn một thao tác cụ thể không. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Khung AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Soạn điều kiện về tài khoản AWS, CLI profile và SAM CLI. Thêm bước kiểm tra danh tính đang dùng mà không ghi thông tin xác thực. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Chuẩn bị SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) · [Cloud Journey: AWS CLI](https://000011.awsfcaj.com/) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** So sánh các Region dự kiến cho mô hình Bedrock và phiên âm tiếng Việt. Ghi lựa chọn còn cần chạy thử trong lab. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Mô hình Bedrock theo Region](https://docs.aws.amazon.com/bedrock/latest/userguide/models-regions.html) · [Ngôn ngữ Amazon Transcribe hỗ trợ](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Liệt kê số lượt gọi API, dung lượng tệp, số phút phiên âm và mức dùng mô hình mỗi tháng để làm đầu vào dự toán. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [AWS Pricing Calculator](https://docs.aws.amazon.com/pricing-calculator/latest/userguide/what-is-pricing-calculator.html) · Đặc tả FinMate AI, v4 |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Kiểm tra dự toán có ghi rõ giả định và ngưỡng cảnh báo chi phí dự kiến cho tài khoản lab. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [AWS Pricing Calculator](https://docs.aws.amazon.com/pricing-calculator/latest/userguide/what-is-pricing-calculator.html) · [Cloud Journey: AWS Budgets](https://000007.awsfcaj.com/) |

### Kết quả đạt được tuần 14:

* **[Đề xuất — cần xác nhận]** Mình có thể giải thích kiến trúc bằng cách lần theo luồng gọi API, luồng tải tệp và luồng sự kiện chạy nền.
* **[Đề xuất — cần xác nhận]** Mình biết cách chuyển thông tin về Region, công cụ và mức sử dụng dự kiến thành danh sách điều kiện thực hành và giả định chi phí.
