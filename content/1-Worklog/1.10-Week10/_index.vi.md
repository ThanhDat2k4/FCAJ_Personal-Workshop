---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* **[Đề xuất — cần xác nhận]** Mình muốn hiểu cách ứng dụng cho trình duyệt tải một tệp lên bucket riêng tư.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Buổi 1 | **[Đề xuất — cần xác nhận]** Phác thảo luồng từ ứng dụng ký URL đến trình duyệt tải tệp. Xác định vì sao bucket vẫn có thể để riêng tư. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cloud Journey: Bảo mật S3](https://000069.awsfcaj.com/) · [Presigned URL của Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Buổi 2 | **[Đề xuất — cần xác nhận]** Đọc ví dụ tải tệp, xác định bucket, object key, phương thức HTTP và hạn dùng. Ghi các thông số client cần dùng đúng. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Tải tệp lên bằng presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |
| Buổi 3 | **[Đề xuất — cần xác nhận]** Chọn object key mẫu và lập cách kiểm tra tệp tải lên bằng prefix và kích thước object. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Tải tệp lên bằng presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) · [Cloud Journey: Amazon S3](https://000057.awsfcaj.com/) |
| Buổi 4 | **[Đề xuất — cần xác nhận]** Đối chiếu lượt tải hợp lệ với lượt dùng URL đã hết hạn hoặc gửi header khác giá trị đã ký. Ghi thông số cần rà cho mỗi ca. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Presigned URL của Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) · [Tải tệp lên bằng presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |
| Buổi 5 | **[Đề xuất — cần xác nhận]** Xem cấu hình CORS cho trình duyệt và xác định phần cần kiểm tra nếu yêu cầu trực tiếp chạy được còn lượt tải bằng trình duyệt gặp lỗi. | Cần xác nhận | Cần xác nhận | Nguồn gợi ý — [Cấu hình S3 CORS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ManageCorsUsing.html) · [Tải tệp lên bằng presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |

### Kết quả đạt được tuần 10:

* **[Đề xuất — cần xác nhận]** Mình mô tả được cách presigned URL gắn với một thao tác S3, một object key và thời gian hết hạn.
* **[Đề xuất — cần xác nhận]** Khi tải tệp gặp lỗi, mình biết cần rà phương thức HTTP, header đã ký, thời hạn URL và CORS của trình duyệt trước khi kiểm tra object.
