---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Chọn danh tính phù hợp cho công việc hằng ngày và đọc policy theo từng yêu cầu cụ thể.
* Phân biệt quyền của nhóm với quyền tạm thời khi chuyển role.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Em so sánh quyền của người dùng root với danh tính dùng thường ngày. Xem MFA bổ sung bước xác minh nào khi đăng nhập. | 13/07/2026 | 13/07/2026 | [Root user](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html) · [MFA](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html) |
| 3 | Em vẽ lại quan hệ giữa user, group và policy trong ví dụ IAM. Xét trường hợp một thành viên rời nhóm và xác định quyền nào cần kiểm tra lại. | 14/07/2026 | 14/07/2026 | [IAM users & groups](https://000002.awsfcaj.com/vi/1-introduction/1.1-group-user/) · [IAM policy](https://000002.awsfcaj.com/vi/1-introduction/1.2-iam-policy/) |
| 4 | Em đọc các trường Effect, Action và Resource. Dùng ví dụ đọc một tệp S3 để phân biệt quyền liệt kê bucket với quyền lấy nội dung tệp. | 15/07/2026 | 15/07/2026 | [IAM policy](https://000002.awsfcaj.com/vi/1-introduction/1.2-iam-policy/) |
| 5 | Em theo dõi các bước chuyển role trong bài lab. So sánh chính sách tin cậy của role với chính sách quy định những thao tác role được phép thực hiện. | 16/07/2026 | 16/07/2026 | [IAM role](https://000002.awsfcaj.com/vi/1-introduction/1.3-iam-role/) · [Switch role](https://000002.awsfcaj.com/vi/4-switch-roles/4.3-switchrole/) |
| 6 | Em thử giải thích vì sao một thành viên có thể đọc tệp nhưng không thể sửa tệp. Em lần theo nhóm, policy và role đang dùng để xác định quyền nào áp dụng cho yêu cầu. | 17/07/2026 | 17/07/2026 | [IAM users and groups](https://000002.awsfcaj.com/vi/1-introduction/1.1-group-user/) · [IAM policies](https://000002.awsfcaj.com/vi/1-introduction/1.2-iam-policy/) · [IAM roles](https://000002.awsfcaj.com/vi/1-introduction/1.3-iam-role/) |

### Kết quả đạt được ở tuần 3:

* Em biết khi nào cần dùng root và vì sao nên bật MFA. Với việc thường ngày, em chọn danh tính chỉ có các quyền cần thiết.
* Khi gặp AccessDenied, em sẽ kiểm tra danh tính hiện tại, hành động và tài nguyên bị từ chối trước khi đề nghị bổ sung quyền.
