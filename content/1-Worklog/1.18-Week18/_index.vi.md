---
title: "Worklog Tuần 18"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.18. </b> "
---

### Mục tiêu tuần 18:

* Tạo bản nháp có thể chỉnh sửa từ câu nhập tự nhiên.
* Phát hiện đầu ra thiếu hoặc sai dữ liệu.
* Kiểm soát việc gửi lại và xác nhận lặp.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Ngày tham dự sự kiện đã xác nhận. Các ngày làm dự án là lịch dự kiến để đối chiếu.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Dùng câu “ăn sáng 12 nghìn, gửi xe 8 nghìn” để xác định hai dòng mong đợi. Xem cách truyền nội dung và gợi ý ngày vào POST /expenses/text. | 26/10/2026 | 26/10/2026 | [Bedrock – Prompt design](https://docs.aws.amazon.com/bedrock/latest/userguide/design-a-prompt.html) · [Bedrock – Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Thứ Ba | Tìm hiểu cách gọi Nova Lite qua Converse với inference profile APAC. Tách quy tắc hệ thống khỏi câu người dùng nhập và bổ sung mốc ngày để diễn giải “hôm nay”, “hôm qua”. | 27/10/2026 | 27/10/2026 | [Bedrock – Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) · [Bedrock – Inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html) |
| Thứ Tư | Theo dõi bước bỏ khung mã quanh JSON và kiểm tra tiền, ngày. Đọc ca giả lập đầu ra thiếu trường để xác định khi nào phải chuyển sang rà soát. | 28/10/2026 | 28/10/2026 | [Python – JSON](https://docs.python.org/3.12/library/json.html) · [Bedrock – Prompt design](https://docs.aws.amazon.com/bedrock/latest/userguide/design-a-prompt.html) |
| Thứ Năm | So sánh hai lần gửi văn bản dùng cùng Idempotency-Key khi job còn chạy và khi đã có kết quả. Kiểm tra liên kết từ khóa chống trùng tới job cũ. | 29/10/2026 | 29/10/2026 | [Lambda – Idempotency](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) · [DynamoDB – Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Thứ Sáu | Lần theo thao tác sửa nháp rồi xác nhận. Đọc điều kiện PREVIEW trong giao dịch ghi và ca giả lập nhấn xác nhận hai lần. | 30/10/2026 | 30/10/2026 | [DynamoDB – TransactWriteItems](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html) · [Lambda – Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) |
| Thứ Bảy | Em tham dự FCAJ Community Day tại Bitexco. Phiên AWS Lambda Web Functions – Rethinking Serverless Web Architecture giúp em nhìn lại cách ứng dụng web tiếp nhận yêu cầu trên Lambda. | 31/10/2026 | 31/10/2026 | [Event 4](../../4-eventparticipated/4.4-event4/) |

### Kết quả đạt được tuần 18:

* Em kiểm tra cả nội dung từng dòng sau khi đọc được JSON. Một câu tách đúng tổng tiền vẫn có thể gán sai số tiền cho từng khoản.
* Em phân biệt hai lần nhấn gửi văn bản với hai lần xác nhận nháp. Trường hợp đầu dựa vào khóa gửi lại, trường hợp sau dựa vào trạng thái job và thao tác ghi nguyên tử.
* Nếu kết quả vẫn sai sau số lần thử cho phép, em giữ lựa chọn nhập tay. Các ca giả lập giúp kiểm tra logic xử lý lỗi, còn độ chính xác tiếng Việt cần được đo riêng.
