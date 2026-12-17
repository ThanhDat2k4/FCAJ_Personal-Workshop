---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* **[Đề xuất — cần xác nhận]** Theo dõi quá trình tạo và xác nhận tài khoản ứng dụng.
* Nhận biết mục đích của từng loại token.
* Xác định bước kiểm tra quyền trước khi trả dữ liệu.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Ngoài ngày 02/09, em cần đối chiếu lịch nghỉ của công ty để giữ lại đúng buổi học ngày 01/09 hoặc 03/09.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Đọc cấu hình user pool và app client. Đối chiếu các trường đăng ký với thông tin cần xác nhận trước lần đăng nhập đầu tiên. | 31/08/2026 | 31/08/2026 | [User pool](https://000081.awsfcaj.com/vi/2-create-user-pool/) · [Cognito API](https://000081.awsfcaj.com/vi/3-create-api-and-lambda-function/) |
| Thứ Ba | Lịch nghỉ liền kề 02/09 cần xác nhận. Nếu có buổi học, lần theo ba bước đăng ký, xác nhận và đăng nhập trong ví dụ, rồi đối chiếu với các màn hình tương ứng. | 01/09/2026 | 01/09/2026 | [Cognito API](https://000081.awsfcaj.com/vi/3-create-api-and-lambda-function/) · [Frontend](https://000081.awsfcaj.com/vi/4-test-front-end/) · [Quốc khánh 2026](https://xaydungchinhsach.chinhphu.vn/thong-bao-lich-nghi-le-quoc-khanh-2026-119260729092042494.htm) |
| Thứ Tư | Nghỉ lễ Quốc khánh. Không ghi hoạt động thực tập. | 02/09/2026 | 02/09/2026 | [Quốc khánh 2026](https://xaydungchinhsach.chinhphu.vn/thong-bao-lich-nghi-le-quoc-khanh-2026-119260729092042494.htm) |
| Thứ Năm | Lịch nghỉ liền kề 02/09 cần xác nhận. Nếu có buổi học, so sánh ID token với access token và tìm trường thể hiện thời điểm hết hạn trong JWT mẫu. | 03/09/2026 | 03/09/2026 | [Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) · [Quốc khánh 2026](https://xaydungchinhsach.chinhphu.vn/thong-bao-lich-nghi-le-quoc-khanh-2026-119260729092042494.htm) |
| Thứ Sáu | Xem cách gắn Cognito authorizer vào một phương thức REST API. Lập các tình huống cần kiểm tra khi thiếu token, token hết hạn và người dùng yêu cầu dữ liệu của tài khoản khác. | 04/09/2026 | 04/09/2026 | [REST API authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |

### Kết quả đạt được tuần 10:

* **[Đề xuất — cần xác nhận]** Em phân biệt được nơi quản lý tài khoản người dùng là user pool và cấu hình ứng dụng kết nối với pool là app client.
* Khi đọc JWT, em biết tìm thông tin danh tính trong ID token, còn phạm vi truy cập API có thể được thể hiện bằng scope trong access token.
* Em sẽ tách hai câu hỏi khi bảo vệ API. Token có hợp lệ không, và người dùng này có được phép xem bản ghi đang yêu cầu không? Câu hỏi thứ hai cần được kiểm tra ở phía ứng dụng.
