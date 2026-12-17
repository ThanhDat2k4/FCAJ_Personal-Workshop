---
title: "Worklog Tuần 15"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.15. </b> "
---

### Mục tiêu tuần 15:

* Tách cấu hình lab khỏi môi trường đang phục vụ người dùng.
* Đọc cách SAM khai báo tài nguyên và quyền của hàm.
* Thiết kế khóa cho truy vấn theo người dùng và tháng.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Ngày tham dự sự kiện đã xác nhận. Các ngày làm dự án là lịch dự kiến để đối chiếu.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Rà phiên bản Python, Node.js và các thư viện cần cài. Tách môi trường Python của backend khỏi bước cài frontend bằng npm ci. | 05/10/2026 | 05/10/2026 | [AWS SAM – Prerequisites](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/prerequisites.html) · [Python – venv](https://docs.python.org/3.12/library/venv.html) · [npm ci](https://docs.npmjs.com/cli/v10/commands/npm-ci/) |
| Thứ Ba | Tìm cách chọn profile trên AWS CLI và đặt Region trong cấu hình SAM. Trước khi duyệt change set, kiểm tra danh tính, Region Singapore và tên stack. | 06/10/2026 | 06/10/2026 | [SAM CLI – Configuration](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-config.html) · [AWS CLI – Caller identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) · [CloudFormation – Change sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html) |
| Thứ Tư | Phác các dòng PROFILE, EXPENSE và INCOME của cùng một người. Thử trên giấy khoảng sort key cần đọc để lấy riêng khoản chi trong tháng. | 07/10/2026 | 07/10/2026 | [DynamoDB – Sort keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-sort-keys.html) · [DynamoDB – Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Thứ Năm | Em tham dự AWS for Software & Financial Services Companies Day tại Sheraton Saigon Grand Opera và tham gia Workshop B về xây dựng, triển khai AI agent trên Amazon Bedrock AgentCore bằng Kiro. | 08/10/2026 | 08/10/2026 | [Event 3](../../4-eventparticipated/4.3-event3/) |
| Thứ Sáu | Đọc cấu hình TTL của bảng và các điều kiện ghi. Đối chiếu quyền truy vấn của hàm báo cáo với quyền cập nhật của hàm quản lý giao dịch. | 09/10/2026 | 09/10/2026 | [DynamoDB – TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) · [DynamoDB – Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) · [Lambda – Execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) |

### Kết quả đạt được tuần 15:

* Trong mô hình một bảng, em dùng `USER#<sub>` để gom dữ liệu theo chủ sở hữu. Tiền tố EXPENSE và ngày ISO giúp em giới hạn truy vấn vào đúng kỳ.
* Em phân biệt được TTL dùng để dọn dữ liệu bất đồng bộ với điều kiện ghi dùng để kiểm tra trạng thái ngay khi cập nhật.
* Workshop B giúp em phân biệt việc triển khai một agent trên AgentCore với cách FinMate AI gọi mô hình qua Bedrock Converse.
