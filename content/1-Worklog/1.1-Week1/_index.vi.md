---
title: "Worklog Tuần 1"
  
date: 2026-07-03
 
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* **[Đề xuất — cần xác nhận]** Tài khoản AWS, theo dõi chi phí và IAM. Mình muốn có môi trường thực hành mà mình biết đang dùng tài khoản nào, theo dõi được chi phí và giải thích được ai có quyền làm gì.
* Bản ghi nháp ban đầu của mình có nhắc đến AWS Free Tier, AWS Budgets và IAM. Mình giữ các chủ đề này để đối chiếu thời điểm thực hành và cấu hình đã làm.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Xem lại cách chuẩn bị tài khoản và phân biệt người dùng root với danh tính dùng hằng ngày. Đối chiếu với danh sách bước thiết lập. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Tài khoản AWS](https://000001.awsfcaj.com/) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Đặt ngân sách nhỏ cho tài khoản lab và xem cách đặt ngưỡng cảnh báo qua email. Đối chiếu ngưỡng và người nhận trong AWS Budgets. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: AWS Budgets](https://000007.awsfcaj.com/) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Lần theo cách một policy cấp quyền cho IAM user thông qua nhóm. Dùng một thao tác được phép và một thao tác bị từ chối để đối chiếu. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: IAM](https://000002.awsfcaj.com/) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** So sánh role mà ứng dụng đảm nhận với quyền gắn cho người dùng. Đối chiếu đối tượng được tin cậy và các thao tác role cho phép. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: IAM role](https://000048.awsfcaj.com/) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Xem lại profile và Region mặc định của AWS CLI. Tìm đầu ra `aws sts get-caller-identity` đã che thông tin nhạy cảm để xác định danh tính đang dùng. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: AWS CLI](https://000011.awsfcaj.com/) |

### Kết quả đạt được tuần 1:

* **[Đề xuất — cần xác nhận]** Mình phân biệt được người dùng root của tài khoản AWS với danh tính dùng hằng ngày. Khi dùng CLI, mình biết cách kiểm tra danh tính hiện tại bằng lệnh `aws sts get-caller-identity`.
* **[Đề xuất — cần xác nhận]** Mình có thể lần theo quyền từ IAM policy gắn cho nhóm đến người dùng trong nhóm, rồi xem policy có áp dụng cho đúng thao tác và tài nguyên cần truy cập hay không.
* **[Đề xuất — cần xác nhận]** Mình giải thích được cách AWS Budgets dùng ngưỡng để báo chi phí. Khi có cảnh báo, mình biết cần kiểm tra mức chi, vì chi phí vẫn có thể tiếp tục phát sinh.
