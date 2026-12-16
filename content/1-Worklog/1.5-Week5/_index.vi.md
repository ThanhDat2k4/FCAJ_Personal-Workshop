---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* **[Đề xuất — cần xác nhận]** Amazon DynamoDB và cách truy vấn dữ liệu. Mình muốn chọn khóa dựa trên câu hỏi ứng dụng cần trả lời, chẳng hạn làm sao lấy các bản ghi của một người dùng theo thứ tự.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Xem partition key và sort key qua bảng lab nhỏ. Kiểm tra tổ hợp khóa nào định danh một mục dữ liệu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Tạo bản ghi mẫu cho hai người dùng. Kiểm tra các khóa mẫu có tách được dữ liệu của từng người và giữ thứ tự trong mỗi phân vùng không. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Truy vấn theo một partition key và thêm điều kiện cho sort key. So sánh các mục trả về với bộ dữ liệu nhỏ đã chuẩn bị. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) · [Điều kiện khóa DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Đối chiếu bài DynamoDB với bài nhập môn RDS. Dùng một câu hỏi tra cứu cụ thể để giải thích hai cách thiết kế trả lời ra sao. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Amazon RDS](https://000005.awsfcaj.com/) · [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Xem cách lưu khoản chi và hạn mức của một người dùng trong cùng bảng. Phác thảo khóa rồi đối chiếu với các truy vấn ứng dụng cần. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) |

### Kết quả đạt được tuần 5:

* **[Đề xuất — cần xác nhận]** Mình giải thích được cách partition key gom các mục dữ liệu liên quan trong DynamoDB và cách sort key sắp xếp chúng trong cùng nhóm. Với bảng dùng khóa chính ghép, hai khóa này kết hợp để xác định một mục dữ liệu.
* **[Đề xuất — cần xác nhận]** Với FinMate AI, mình có thể phác thảo truy vấn chi tiêu theo tháng bằng partition key `USER#<id>` và tiền tố sort key `EXPENSE#YYYY-MM`. Tiền tố này giúp lấy đúng các khoản chi của người dùng trong tháng cần xem và loại các bản ghi hạn mức.
