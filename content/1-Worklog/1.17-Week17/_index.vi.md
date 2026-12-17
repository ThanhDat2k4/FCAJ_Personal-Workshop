---
title: "Worklog Tuần 17"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.17. </b> "
---

### Mục tiêu tuần 17:

* Quy định ngày ghi nhận và đơn vị tiền tệ.
* Quản lý thay đổi khi hai phiên cùng mở một giao dịch.
* Tách cách tính dòng tiền khỏi cách tính mức sử dụng ngân sách.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Lịch phân bổ công việc theo ngày cần đối chiếu lại.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Liệt kê thao tác cho từng loại giao dịch. Đối chiếu thêm và xóa khoản thu với luồng thêm, sửa và xóa khoản chi. | 19/10/2026 | 19/10/2026 | [DynamoDB – CRUD](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html) · [API Gateway – Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Thứ Ba | Theo dõi cách kiểm tra số tiền VND nguyên và xử lý Decimal. Xét khoản chi lúc 00:30 đầu tháng theo giờ Việt Nam khi UTC vẫn ở tháng trước. | 20/10/2026 | 20/10/2026 | [Python – Decimal](https://docs.python.org/3.12/library/decimal.html) · [Python – zoneinfo](https://docs.python.org/3.12/library/zoneinfo.html) |
| Thứ Tư | Phác tình huống đổi ngày mua sang tháng khác. Xem cách thay khóa giao dịch, kiểm tra version và tính lại hạn mức của các kỳ liên quan. | 21/10/2026 | 21/10/2026 | [DynamoDB – Optimistic locking](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBMapper.OptimisticLocking.html) · [DynamoDB – Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |
| Thứ Năm | Xem điều kiện xóa danh mục tùy chỉnh khi còn khoản chi. Theo dõi cách chọn danh mục đích bằng moveTo và giữ lại danh mục mặc định. | 22/10/2026 | 22/10/2026 | [DynamoDB – Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) · [DynamoDB – TransactWriteItems](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html) |
| Thứ Sáu | Dùng hạn mức minh họa 25.000 đồng. Tính tỷ lệ sau hai khoản chi 12.000 và 8.000 đồng, rồi thêm 5.000 đồng và xét trường hợp có thêm thu nhập. | 23/10/2026 | 23/10/2026 | [Python – Decimal](https://docs.python.org/3.12/library/decimal.html) · [DynamoDB – Update expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.UpdateExpressions.html) |

### Kết quả đạt được tuần 17:

* Em dùng spentDate để xếp giao dịch vào kỳ, còn createdAt cho biết thời điểm tạo. Nhờ vậy em có thể giải thích khoản ghi bù hôm qua xuất hiện ở đâu.
* Khi hai phiên cùng sửa, em dựa vào version để nhận ra bản cũ. Phản hồi 409 là dấu hiệu cần tải lại dữ liệu trước khi sửa tiếp.
* Trong ví dụ, mức chi lần lượt đạt 80% và 100%. Em tính khoản thu vào chênh lệch thu chi, nên việc nhận thêm tiền không làm giảm tỷ lệ đã chi.
