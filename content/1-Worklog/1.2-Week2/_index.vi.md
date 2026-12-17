---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* **[Đề xuất — cần xác nhận]** Chọn cách đăng nhập phù hợp cho công việc hằng ngày.
* Đọc một policy để biết ai có thể làm gì trên tài nguyên nào.
* Kiểm tra danh tính dùng cho AWS CLI và cách theo dõi chi phí thực hành.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Các đầu việc và nguồn dưới đây là gợi ý để em đối chiếu với lịch thực tế.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | So sánh quyền của người dùng root với danh tính dùng thường ngày. Xem MFA bổ sung bước xác minh nào khi đăng nhập. | 06/07/2026 | 06/07/2026 | [Root user](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html) · [MFA](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html) |
| Thứ Ba | Vẽ lại quan hệ giữa user, group và policy trong ví dụ IAM. Xét trường hợp một thành viên rời nhóm và xác định quyền nào cần kiểm tra lại. | 07/07/2026 | 07/07/2026 | [IAM users & groups](https://000002.awsfcaj.com/vi/1-introduction/1.1-group-user/) · [IAM policy](https://000002.awsfcaj.com/vi/1-introduction/1.2-iam-policy/) |
| Thứ Tư | Đọc các trường Effect, Action và Resource. Dùng ví dụ đọc một tệp S3 để phân biệt quyền liệt kê bucket với quyền lấy nội dung tệp. | 08/07/2026 | 08/07/2026 | [IAM policy](https://000002.awsfcaj.com/vi/1-introduction/1.2-iam-policy/) |
| Thứ Năm | Theo dõi các bước chuyển role trong bài lab. So sánh chính sách tin cậy của role với chính sách quy định những thao tác role được phép thực hiện. | 09/07/2026 | 09/07/2026 | [IAM role](https://000002.awsfcaj.com/vi/1-introduction/1.3-iam-role/) · [Switch role](https://000002.awsfcaj.com/vi/4-switch-roles/4.3-switchrole/) |
| Thứ Sáu | Xem cách chọn profile và Region trên CLI, rồi đọc kết quả mẫu của `aws sts get-caller-identity`. Tìm vị trí đặt ngưỡng cảnh báo chi phí cho tài khoản thực hành. | 10/07/2026 | 10/07/2026 | [AWS CLI](https://000011.awsfcaj.com/vi/3-installcli/) · [GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) · [Cost Budget](https://000007.awsfcaj.com/vi/2-cost-budgets/) |

### Kết quả đạt được tuần 2:

* **[Đề xuất — cần xác nhận]** Em sẽ dành tài khoản root cho các thao tác bắt buộc phải dùng đến nó. Với công việc thường ngày, em chọn danh tính chỉ có các quyền cần thiết.
* Khi gặp lỗi AccessDenied, em có thể đối chiếu ARN của danh tính đang dùng với thao tác và tài nguyên trong policy. Việc này giúp em tránh cấp thêm quyền quá rộng chỉ để xử lý một lỗi.
* Em phân biệt được cảnh báo ngân sách với giới hạn chi tiêu. Sau khi chi phí chạm ngưỡng, tài nguyên vẫn có thể tiếp tục phát sinh phí.
