---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Kiểm tra tài khoản và Region trước khi thao tác với S3.
* Tìm hiểu cách tổ chức tệp, phục vụ website tĩnh và dọn các phiên bản cũ.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Em đọc hướng dẫn cài AWS CLI và chọn profile. Từ kết quả mẫu của aws sts get-caller-identity, em tìm tài khoản và ARN, rồi kiểm tra riêng Region trong cấu hình. | 03/08/2026 | 03/08/2026 | [AWS CLI](https://000011.awsfcaj.com/vi/3-installcli/) · [Profiles](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) · [GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) |
| 3 | Em xem cấu trúc bộ tệp của trang mẫu. So sánh key của index.html ở cấp gốc với images/logo.png và tìm phần prefix dùng để nhóm các ảnh. | 04/08/2026 | 04/08/2026 | [S3 upload](https://000057.awsfcaj.com/vi/2-prerequiste/2.2-uploaddata/) · [S3 object keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html) |
| 4 | Em đọc cấu hình Block Public Access. Xét hai yêu cầu đọc cùng một ảnh, một từ danh tính được cấp quyền và một từ khách ẩn danh. | 05/08/2026 | 05/08/2026 | [Block Public Access](https://000057.awsfcaj.com/vi/4-blockpublicaccess/) |
| 5 | Em theo dõi cách khai báo trang mặc định trên website endpoint. Kiểm tra tên tệp, chữ hoa và chữ thường nếu đường dẫn gốc không trả về trang mong muốn. | 06/08/2026 | 06/08/2026 | [Website hosting](https://000057.awsfcaj.com/vi/3-staticwebsite/) · [Website endpoint](https://000057.awsfcaj.com/vi/6-testwebsite/) |
| 6 | Em xét trường hợp thay logo hai lần rồi xóa tệp. Em xem các phiên bản và delete marker cần dọn để bucket thực sự trống. | 07/08/2026 | 07/08/2026 | [Versioning](https://000057.awsfcaj.com/vi/8-versioning/) · [Clean up](https://000057.awsfcaj.com/vi/11-cleanup/) |

### Kết quả đạt được ở tuần 6:

* Em biết kiểm tra danh tính CLI trước khi thao tác và dùng prefix để tìm nhóm ảnh trong bucket.
* Nếu trang mở được nhưng thiếu logo, em sẽ kiểm tra object key và quyền đọc ảnh. Với bucket bật versioning, em còn cần kiểm tra phiên bản cũ sau khi xóa.
