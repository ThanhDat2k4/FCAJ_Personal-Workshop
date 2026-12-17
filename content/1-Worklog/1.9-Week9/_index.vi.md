---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* **[Đề xuất — cần xác nhận]** Nhận diện sự kiện đầu vào và phần xử lý của Lambda.
* Đọc cấu hình nối một phương thức HTTP với hàm xử lý.
* Theo dõi một lượt gọi từ phản hồi HTTP tới log.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Các đầu việc và nguồn dưới đây là gợi ý để em đối chiếu với lịch thực tế.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Đọc hàm xử lý ảnh mẫu và tìm runtime, handler cùng dữ liệu đầu vào. Phác lại luồng khi một object được tải lên S3. | 24/08/2026 | 24/08/2026 | [Lambda](https://000078.awsfcaj.com/vi/2-resize-image-function/2-1-create-lambda-function/) · [S3 event](https://000078.awsfcaj.com/vi/2-resize-image-function/2-4-test-lambda-function/) |
| Thứ Ba | Tách quyền gọi hàm khỏi quyền hàm dùng để đọc và ghi ảnh. Đối chiếu các thao tác S3 với tài nguyên trong execution role. | 25/08/2026 | 25/08/2026 | [IAM policy](https://000078.awsfcaj.com/vi/2-resize-image-function/2-3-create-policy-access-s3/) · [IAM role](https://000002.awsfcaj.com/vi/1-introduction/1.3-iam-role/) |
| Thứ Tư | Đọc phần khai báo API trong ví dụ SAM. Ghép đường dẫn và phương thức HTTP với hàm tương ứng rồi tìm vị trí các tham số trong proxy event. | 26/08/2026 | 26/08/2026 | [AWS SAM](https://000066.awsfcaj.com/vi/3-deployapp/3.2-backend/3.2.1-infrastructure/) · [Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Thứ Năm | Soạn hai yêu cầu mẫu, một hợp lệ và một thiếu trường bắt buộc. Viết phản hồi dự kiến cho từng trường hợp với statusCode và body. | 27/08/2026 | 27/08/2026 | [Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Thứ Sáu | Đọc các dòng START, END và REPORT của Lambda. Dùng RequestId trong ví dụ để ghép các dòng thuộc cùng lượt gọi và tìm thời gian xử lý. | 28/08/2026 | 28/08/2026 | [CloudWatch Logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-view.html) |

### Kết quả đạt được tuần 9:

* **[Đề xuất — cần xác nhận]** Em có thể lần theo một yêu cầu từ phương thức và đường dẫn tại API Gateway tới event mà handler nhận được. Với proxy integration, hàm cũng quyết định mã HTTP trả về.
* Nếu Lambda chạy được nhưng không đọc được ảnh, em sẽ xem quyền trên object của execution role trước khi sửa cấu hình API.
* Khi nhiều lượt gọi xuất hiện sát nhau, em biết dùng RequestId để đọc đúng nhóm log và tìm thời gian xử lý trong dòng REPORT.
