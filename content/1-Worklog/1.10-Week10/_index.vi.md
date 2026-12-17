---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Chọn khóa theo cách người dùng muốn tìm dữ liệu.
* Theo dõi một yêu cầu từ API Gateway đến hàm Lambda.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Em đọc ví dụ bảng Music. Xác định thông tin nào mô tả một bài hát và tổ hợp nào phân biệt hai bài của cùng nghệ sĩ. | 31/08/2026 | 31/08/2026 | [DynamoDB](https://000060.awsfcaj.com/vi/1-introduce/1.1-corecomponentsofamazondynamodb/) · [Primary key](https://000060.awsfcaj.com/vi/1-introduce/1.2-primarykey/) |
| 3 | Em xem cách tìm bài hát theo nghệ sĩ bằng Query. Em thử thay nghệ sĩ bằng mã người dùng và tên bài hát bằng ngày kèm mã giao dịch để tìm các khoản chi trong tháng. | 01/09/2026 | 01/09/2026 | [Query](https://000060.awsfcaj.com/vi/2-prerequiste/2.1-useawsmanagementconsole/2.1.6-querydata/) · [Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · [Query and Scan](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-query-scan.html) |
| 4 | Nghỉ lễ Quốc khánh. Không ghi hoạt động thực tập. | 02/09/2026 | 02/09/2026 | — |
| 5 | Em đọc hàm Lambda xử lý ảnh và đối chiếu dữ liệu trong sự kiện mẫu với các trường mà hàm đọc. Em ghi lại cách kiểm tra kết quả khi gọi thử. | 03/09/2026 | 03/09/2026 | [Lambda](https://000078.awsfcaj.com/vi/2-resize-image-function/2-1-create-lambda-function/) · [Test event](https://000078.awsfcaj.com/vi/2-resize-image-function/2-4-test-lambda-function/) |
| 6 | Em đọc phần khai báo API trong ví dụ SAM. Ghép đường dẫn và phương thức HTTP với hàm tương ứng rồi tìm vị trí các tham số trong proxy event. | 04/09/2026 | 04/09/2026 | [AWS SAM](https://000066.awsfcaj.com/vi/3-deployapp/3.2-backend/3.2.1-infrastructure/) · [Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |

### Kết quả đạt được ở tuần 10:

* Với bảng giao dịch, em có thể dùng mã người dùng làm partition key và đặt ngày theo dạng YYYY-MM-DD ở đầu sort key. Nhờ đó, em có thể dùng tiền tố năm và tháng để lấy các khoản chi của một người.
* Khi API trả về dữ liệu khác dự kiến, em biết kiểm tra phương thức và đường dẫn trước, rồi xem sự kiện Lambda nhận được và phản hồi mà hàm trả về.
