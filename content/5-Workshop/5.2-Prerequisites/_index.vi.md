---
title : "Điều kiện tiên quyết"
date : 2024-01-01 
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

# Chuẩn bị tài khoản và công cụ

- Dùng tài khoản AWS riêng cho lab, MFA và profile tạm thời, tránh dùng root. Chọn Singapore (`ap-southeast-1`). Kiểm tra AWS Budgets, đặt ngưỡng email phù hợp với [Chi phí và đánh giá kiến trúc](../5.5-testing-and-monitoring/5.5.2-cost-and-well-architected/). Cảnh báo có thể đến trễ và không tự chặn chi phí.
- Trong Bedrock, kiểm tra quyền dùng `apac.amazon.nova-lite-v1:0` và hạn mức. Chính sách tổ chức phải cho phép gọi mô hình tại các vùng đích của profile. Suy luận có thể diễn ra ngoài Singapore. Chỉ dùng dữ liệu giả.
- Chuẩn bị hai hộp thư thử, trình duyệt mới, ảnh hóa đơn giả và micro nếu thử ghi âm. Trên Windows dùng PowerShell, Git, Python 3.12, Node.js 22.12 trở lên, npm, AWS CLI v2, SAM CLI và trình soạn thảo như VS Code.

#### Phân quyền

Người triển khai cần tạo và xem change set CloudFormation, tải gói lên S3, tạo và chuyển giao vai trò IAM cho dịch vụ, quản lý các tài nguyên trong template và đọc CloudWatch. Giới hạn `iam:PassRole` theo vai trò lab. Chỉ cần quyền Amplify nếu làm Lab 6.

Đối chiếu `Policies` trong [template SAM](https://github.com/ThanhDat2k4/FinMate-AI/blob/898c4992dcc9c229317dab3170e601c0ff484d0f/template.yaml) với từng hàm. Ví dụ ReceiptFunction đọc ảnh và gọi AnalyzeExpense, còn TextExpenseFunction cần InvokeModel. Không đưa khóa AWS vào trình duyệt hoặc Git.

#### Tài liệu tham khảo

[Lambda – Execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) · [Bedrock – Inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html) · [SAM CLI – Configuration](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-config.html)

---

[Workshop](../) · Tiếp theo → [Chuẩn bị mã nguồn](../5.3-backend-deployment/)
