---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* **[Đề xuất — cần xác nhận]** Đọc đường dẫn tệp theo cách S3 tổ chức object.
* Phân biệt quyền đọc tệp riêng tư với truy cập website công khai.
* Tính đến phiên bản cũ khi dọn dữ liệu lab.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Các đầu việc và nguồn dưới đây là gợi ý để em đối chiếu với lịch thực tế.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Xem cấu trúc bộ tệp của trang mẫu. So sánh key của index.html ở cấp gốc với images/logo.png và tìm phần prefix dùng để nhóm các ảnh. | 27/07/2026 | 27/07/2026 | [S3 upload](https://000057.awsfcaj.com/vi/2-prerequiste/2.2-uploaddata/) |
| Thứ Ba | Đọc cấu hình Block Public Access. Xét hai yêu cầu đọc cùng một ảnh, một từ danh tính được cấp quyền và một từ khách ẩn danh. | 28/07/2026 | 28/07/2026 | [Block Public Access](https://000057.awsfcaj.com/vi/4-blockpublicaccess/) |
| Thứ Tư | Theo dõi cách khai báo trang mặc định trên website endpoint. Kiểm tra tên tệp, chữ hoa và chữ thường nếu đường dẫn gốc không trả về trang mong muốn. | 29/07/2026 | 29/07/2026 | [Website hosting](https://000057.awsfcaj.com/vi/3-staticwebsite/) · [Website endpoint](https://000057.awsfcaj.com/vi/6-testwebsite/) |
| Thứ Năm | Xét tình huống tải hai bản logo lên cùng một key khi bật Versioning. So sánh cách khôi phục bản cũ với việc dùng Lifecycle để quản lý các phiên bản lâu ngày. | 30/07/2026 | 30/07/2026 | [Versioning](https://000057.awsfcaj.com/vi/8-versioning/) · [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| Thứ Sáu | Đọc trình tự dọn bucket mẫu. Kiểm tra cả phiên bản cũ và delete marker trước khi xóa bucket, đồng thời rà những tài nguyên phụ đã chọn trong bài. | 31/07/2026 | 31/07/2026 | [S3 cleanup](https://000057.awsfcaj.com/vi/11-cleanup/) · [Versioning](https://000057.awsfcaj.com/vi/8-versioning/) |

### Kết quả đạt được tuần 5:

* **[Đề xuất — cần xác nhận]** Em có thể dùng prefix images/ để tìm nhóm ảnh. Toàn bộ chuỗi images/logo.png mới là key của một ảnh cụ thể.
* Khi trang mở được nhưng thiếu logo, em sẽ đối chiếu đường dẫn trong HTML với key trên S3 và quyền đọc chính ảnh đó. Em sẽ giữ dữ liệu riêng tách khỏi phần công khai của bài lab.
* Em biết một lần xóa thông thường có thể chỉ thêm delete marker. Các phiên bản trước đó vẫn chiếm dung lượng cho tới khi được xóa.
