---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* **[Đề xuất — cần xác nhận]** Mình muốn đọc được đầu ra của Textract và Transcribe để biết mỗi dịch vụ phù hợp với bước nào trong luồng nhập liệu.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Xem đầu vào và đầu ra dự kiến của Textract với hóa đơn. Đánh dấu trường tên cửa hàng và tổng tiền. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Phân tích hóa đơn bằng Textract](https://docs.aws.amazon.com/textract/latest/dg/analyzing-document-expense.html) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Đối chiếu trường tóm tắt với các dòng mặt hàng. Chọn một ca cần so văn bản hoặc số tiền với ảnh gốc. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Phân tích hóa đơn bằng Textract](https://docs.aws.amazon.com/textract/latest/dg/analyzing-document-expense.html) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Rà thiết lập ngôn ngữ và định dạng âm thanh cho job phiên âm tiếng Việt. Xác định dữ liệu job cần đọc từ S3. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Ngôn ngữ Amazon Transcribe hỗ trợ](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html) · [Khởi tạo job phiên âm](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Lần theo job từ lúc gửi đến khi hoàn tất hoặc thất bại. Xác định nơi lấy đường dẫn đầu ra khi job thành công. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Khởi tạo job phiên âm](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) · [Sự kiện Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/monitoring-events.html) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** So sánh ảnh hóa đơn và âm thanh mẫu dưới góc độ nguồn dữ liệu. Liệt kê giá trị cần rà trước khi ứng dụng sử dụng. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Phân tích hóa đơn bằng Textract](https://docs.aws.amazon.com/textract/latest/dg/analyzing-document-expense.html) · [Ngôn ngữ Amazon Transcribe hỗ trợ](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html) |

### Kết quả đạt được tuần 11:

* **[Đề xuất — cần xác nhận]** Mình phân biệt được trường tóm tắt và dòng mặt hàng của Textract, đồng thời biết giá trị nào cần so lại với hóa đơn.
* **[Đề xuất — cần xác nhận]** Mình giải thích được cách kiểm tra trạng thái job phiên âm theo lô và tìm bản phiên âm trước khi chuyển sang bước xử lý tiếp theo.
