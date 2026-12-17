---
title: "Worklog Tuần 13"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.13. </b> "
---

### Mục tiêu tuần 13:

* Xác định lúc nào việc ghi chi tiêu dễ bị bỏ sót.
* Chọn những thao tác cần có trong phiên bản đầu.
* Đặt tiêu chí kiểm tra cho từng cách nhập liệu.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Lịch phân bổ công việc theo ngày cần đối chiếu lại.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Phác tình huống một sinh viên vừa trả 12.000 đồng tiền ăn sáng vừa gửi xe hết 8.000 đồng. Xem vì sao việc mở hai biểu mẫu dễ khiến bạn ấy bỏ sót khoản nhỏ. | 21/09/2026 | 21/09/2026 | [AWS – Customer needs](https://docs.aws.amazon.com/wellarchitected/2025-02-25/framework/ops_priorities_ext_cust_needs.html) |
| Thứ Ba | Tách nhu cầu ghi thu nhập khỏi ghi chi tiêu. Liệt kê thông tin cần có để cuối tháng tìm lại một khoản đã chi. | 22/09/2026 | 22/09/2026 | [DynamoDB – Access patterns](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-foundations.html) · [DynamoDB – Sort keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-sort-keys.html) |
| Thứ Tư | So sánh nhập tay với gõ một câu, chụp hóa đơn và ghi âm. Đánh dấu bước người dùng cần kiểm tra lại số tiền ở từng luồng. | 23/09/2026 | 23/09/2026 | [Textract – AnalyzeExpense](https://docs.aws.amazon.com/textract/latest/APIReference/API_AnalyzeExpense.html) · [Transcribe – Start job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) · [Bedrock – Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Thứ Năm | Viết tiêu chí cho ví dụ bữa sáng và gửi xe. Bản nháp phải có hai dòng, tổng chi chỉ tăng 20.000 đồng sau khi xác nhận một lần. | 24/09/2026 | 24/09/2026 | [Lambda – Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) · [DynamoDB – Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |
| Thứ Sáu | Sắp xếp đề xuất theo nhu cầu, cách nhập và kết quả cần thấy trên sổ. Giới hạn phạm vi ở dữ liệu do sinh viên cung cấp, để đồng bộ ngân hàng ngoài phạm vi. | 25/09/2026 | 25/09/2026 | [AWS Serverless Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) · [AWS – Web application](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-application.html) |

### Kết quả đạt được tuần 13:

* Em có thể dùng cùng một tình huống để kiểm tra cả số dòng lẫn tổng tiền. Gộp hai khoản thành một dòng vẫn đúng tổng nhưng mất chi tiết gửi xe.
* Em chọn biểu mẫu cho khoản thu và dành bốn cách nhập cho khoản chi. Cách phân chia này giúp em mô tả rõ phạm vi từng màn hình.
* Em dùng tình huống trên để giải thích nhu cầu thiết kế. Muốn biết ứng dụng thực sự tiết kiệm bao nhiêu thời gian, em còn cần đo với người dùng.
