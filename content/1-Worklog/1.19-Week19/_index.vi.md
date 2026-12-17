---
title: "Worklog Tuần 19"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.19. </b> "
---

### Mục tiêu tuần 19:

* Giới hạn quyền tải ảnh theo từng job.
* Tìm ranh giới giữa lỗi tải tệp và lỗi nhận diện.
* Chọn trường cần đối chiếu trước khi lưu.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Lịch phân bổ công việc theo ngày cần đối chiếu lại.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Tìm hiểu cách dùng Canvas để thu cạnh dài của ảnh về tối đa 2.000 px và xuất JPEG. Đối chiếu kiểu MIME và giới hạn 5 MiB với điều kiện tải lên của ứng dụng. | 02/11/2026 | 02/11/2026 | [MDN – Canvas toBlob](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toBlob) · [S3 – Presigned POST](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html) |
| Thứ Ba | Lần theo POST /upload-url từ lúc tạo job tới khi nhận form ký sẵn. Kiểm tra ràng buộc key, loại tệp, kích thước và thời hạn 300 giây. | 03/11/2026 | 03/11/2026 | [S3 – Presigned POST](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html) · [S3 – POST policy](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTConstructPolicy.html) |
| Thứ Tư | Vẽ đường gửi FormData trực tiếp tới S3. Xem sự kiện tạo object dưới receipts/ kích hoạt ReceiptFunction và điều kiện đổi trạng thái job. | 04/11/2026 | 04/11/2026 | [MDN – FormData](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest_API/Using_FormData_Objects) · [Lambda – S3 events](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html) |
| Thứ Năm | So sánh trường tổng hợp và dòng hàng trong kết quả AnalyzeExpense. Xem dữ liệu nào được chuyển cho Bedrock khi hóa đơn có cả đơn giá và tổng cộng. | 05/11/2026 | 05/11/2026 | [Textract – AnalyzeExpense](https://docs.aws.amazon.com/textract/latest/APIReference/API_AnalyzeExpense.html) · [Bedrock – Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Thứ Sáu | Đối chiếu màn hình sửa nháp với thao tác hủy. Kiểm tra quy tắc lưu ảnh 180 ngày trong S3 và cách xử lý khi mất phản hồi tải lên. | 06/11/2026 | 06/11/2026 | [S3 – Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) · [S3 – Presigned POST](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html) |

### Kết quả đạt được tuần 19:

* Em có thể giải thích vì sao ảnh đi thẳng tới bucket riêng tư. API chỉ cấp biểu mẫu POST giới hạn cho đúng tệp cần tải.
* Với phản hồi 204 từ S3, em mới biết tệp đã được nhận. Em cần xem tiếp trạng thái job để xác định bước đọc hóa đơn có thành công hay không.
* Em sẽ so số tiền trên nháp với dòng tổng cộng trước khi lưu. Khi hủy nháp, em cũng cần phân biệt trạng thái giao dịch với vòng đời ảnh trong S3.
