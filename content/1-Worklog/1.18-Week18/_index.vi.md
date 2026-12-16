---
title: "Worklog Tuần 18"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.18. </b> "
---

### Mục tiêu tuần 18:

* **[Đề xuất — cần xác nhận]** Mình muốn một câu tiếng Việt ngắn có thể thành một hoặc nhiều khoản chi để backend kiểm tra trước khi lưu.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Chuẩn bị câu mẫu có một và hai khoản chi, gồm cách viết tắt như `35k`. Ghi số tiền VND dự kiến cạnh từng câu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Gọi API Bedrock Converse](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Xác định các trường và danh mục được phép cho mỗi khoản. Viết đầu ra mong đợi của ví dụ có hai khoản chi. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [API Converse của Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Soạn bước kiểm tra số tiền bị thiếu, danh mục ngoài danh sách và đầu ra mô hình không đọc được. Ghi trường hợp backend cần từ chối lưu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [API Converse của Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) · Đặc tả FinMate AI, v4 |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Phác thảo yêu cầu và phản hồi của `POST /expenses/text`. Xác định cách người gọi biết có bao nhiêu khoản chi được chấp nhận. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Tích hợp Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Viết bước kiểm tra bằng `GET /expenses` cho cùng người dùng và cùng tháng. Đối chiếu số khoản và tổng tiền dự kiến với câu nhập ban đầu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Điều kiện khóa DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · Đặc tả FinMate AI, v4 |

### Kết quả đạt được tuần 18:

* **[Đề xuất — cần xác nhận]** Mình biết cách dùng các câu chi tiêu tiếng Việt để đặt ca thử cho số tiền, danh mục và tin nhắn chứa nhiều khoản.
* **[Đề xuất — cần xác nhận]** Mình có thể mô tả những gì cần kiểm tra trong phản hồi của mô hình trước khi lưu và cách đối chiếu kết quả API với bản ghi.
