---
title: "Worklog Tuần 12"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.12 </b> "
---

### Mục tiêu tuần 12:

* **[Đề xuất — cần xác nhận]** Phân biệt mô hình tạo sinh với dịch vụ nhận dạng tài liệu và giọng nói.
* Thiết kế đầu vào mẫu và tiêu chí đọc kết quả.
* Chọn phần cần kiểm tra trước khi ứng dụng lưu dữ liệu.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Các đầu việc và nguồn dưới đây là gợi ý để em đối chiếu với lịch thực tế.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Đọc tổng quan Amazon Bedrock và vai trò của foundation model. So sánh yêu cầu tóm tắt một đoạn văn với yêu cầu trích ra các trường cố định. | 14/09/2026 | 14/09/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) · [Prompt design](https://docs.aws.amazon.com/bedrock/latest/userguide/design-a-prompt.html) |
| Thứ Ba | Dùng câu “ăn trưa 45 nghìn” để phác thảo prompt lấy số tiền, nội dung và ngày. Thêm ví dụ thiếu ngày để quy định cách biểu diễn dữ liệu chưa biết. | 15/09/2026 | 15/09/2026 | [Prompt design](https://docs.aws.amazon.com/bedrock/latest/userguide/design-a-prompt.html) |
| Thứ Tư | Xem cách Textract biểu diễn dòng chữ, bảng và cặp khóa–giá trị. Dùng hóa đơn mẫu trên giấy để phân biệt tổng tiền với đơn giá một món. | 16/09/2026 | 16/09/2026 | [Amazon Textract](https://docs.aws.amazon.com/textract/latest/dg/how-it-works-analyzing.html) |
| Thứ Năm | Lần theo một tệp âm thanh từ S3 qua tác vụ phiên âm của Transcribe. Đọc cấu trúc kết quả và đánh dấu những chỗ cần nghe lại nếu số tiền không rõ. | 17/09/2026 | 17/09/2026 | [Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/how-input.html) |
| Thứ Sáu | Phác ba đường nhập liệu cho một ứng dụng chi tiêu. Xác định bước kiểm tra số tiền trước khi ghi và xem số token đầu vào, đầu ra ảnh hưởng ra sao tới chi phí của mô hình tính theo token. | 18/09/2026 | 18/09/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) · [Giá Bedrock](https://aws.amazon.com/bedrock/pricing/) · [Prompt design](https://docs.aws.amazon.com/bedrock/latest/userguide/design-a-prompt.html) |

### Kết quả đạt được tuần 12:

* **[Đề xuất — cần xác nhận]** Em có thể chọn Textract khi cần đọc tài liệu, Transcribe khi đầu vào là giọng nói và cân nhắc Bedrock để diễn giải phần văn bản thu được.
* Với câu “ăn trưa 45 nghìn”, em có thể chuẩn hóa số tiền thành 45000 đồng nhưng vẫn để trống ngày. Kết quả đúng định dạng chưa đủ để kết luận mọi trường đều chính xác.
* Khi chuyển sang FinMate AI, em muốn bắt đầu với vài câu nhập ngắn có đáp án đối chiếu. Trường hợp thiếu số tiền hoặc có hai con số sẽ giúp em xác định lúc nào cần hỏi lại người dùng.
