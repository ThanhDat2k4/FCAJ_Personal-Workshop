---
title: "Worklog Tuần 12"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.12 </b> "
---

### Mục tiêu tuần 12:

* **[Đề xuất — cần xác nhận]** Mình muốn chuyển câu tiếng Việt ngắn thành các trường mà ứng dụng có thể kiểm tra trước khi lưu.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Xem cách chọn mô hình và tạo yêu cầu Converse. Xác định vị trí của tin nhắn đầu vào và nội dung phản hồi. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Mô hình Bedrock theo Region](https://docs.aws.amazon.com/bedrock/latest/userguide/models-regions.html) · [Gọi API Bedrock Converse](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Đặt các trường cho một khoản chi mẫu, gồm mô tả, số tiền VND và danh mục. Viết ví dụ ngắn cho đầu ra mong đợi. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Gọi API Bedrock Converse](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Chuẩn bị câu mẫu có một khoản và hai khoản chi. Kiểm tra đầu ra dự kiến có thể biểu diễn riêng từng khoản. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [API Converse của Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** So sánh câu rõ nghĩa với câu thiếu số tiền. Đặt quy tắc từ chối trường thiếu hoặc yêu cầu người nhập bổ sung. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Gọi API Bedrock Converse](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Rà phản hồi mẫu theo trường đã định và số tiền trong câu gốc. Ghi các bước kiểm tra cần đặt trong mã ứng dụng trước khi lưu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [API Converse của Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) · [Gọi API Bedrock Converse](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |

### Kết quả đạt được tuần 12:

* **[Đề xuất — cần xác nhận]** Mình xác định được mô hình, phần tin nhắn và nội dung sinh ra trong yêu cầu và phản hồi Converse.
* **[Đề xuất — cần xác nhận]** Mình biết cách đối chiếu đầu ra mô hình với câu gốc và kiểm tra cấu trúc, số tiền, danh mục trước khi chấp nhận.
