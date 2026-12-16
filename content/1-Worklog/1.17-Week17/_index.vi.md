---
title: "Worklog Tuần 17"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.17. </b> "
---

### Mục tiêu tuần 17:

* **[Đề xuất — cần xác nhận]** Mình muốn mô hình dữ liệu trả lời được các truy vấn thường dùng trên dashboard cho một người dùng trong một tháng.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Ánh xạ partition key `USER#` với người dùng, rồi dùng hai tiền tố sort key riêng là `EXPENSE#` và `BUDGET#`. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Soạn key mẫu cho hai người dùng trong hai tháng. Thêm một giao dịch sát mốc đổi tháng để làm rõ cách ứng dụng xác định tháng. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Điều kiện khóa DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Phác thảo truy vấn khoản chi trong tháng của một người dùng. Đối chiếu kết quả dự kiến với key mẫu và kiểm tra bản ghi hạn mức nằm ngoài tập kết quả. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Điều kiện khóa DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Phác thảo cách đọc và cập nhật hạn mức. Kiểm tra thao tác áp dụng đúng một người dùng và một tháng ngân sách. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Tính tay tổng chi tháng và tổng theo từng danh mục. Dùng các giá trị đó để đối chiếu phản hồi liệt kê khoản chi. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — Đặc tả FinMate AI, v4 · [Điều kiện khóa DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |

### Kết quả đạt được tuần 17:

* **[Đề xuất — cần xác nhận]** Mình có thể giải thích cách lưu giao dịch và hạn mức trong cùng bảng DynamoDB và phác thảo các truy vấn tách hai loại bản ghi.
* **[Đề xuất — cần xác nhận]** Mình biết cách đặt dữ liệu mẫu để dễ phát hiện trường hợp nhầm người dùng, sai mốc tháng hoặc tính sai tổng chi.
