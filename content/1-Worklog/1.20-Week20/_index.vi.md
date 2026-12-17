---
title: "Worklog Tuần 20"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.20. </b> "
---

### Mục tiêu tuần 20:

* Theo dõi một bản ghi từ trình duyệt tới bản nháp.
* Ghép kết quả phiên âm với đúng job.
* Xác định mốc đo thời gian chờ.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Lịch phân bổ công việc theo ngày cần đối chiếu lại.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Đọc cách MediaRecorder chọn loại âm thanh trình duyệt hỗ trợ và dừng sau 60 giây. Đối chiếu giới hạn 10 MiB trước khi tải lên. | 09/11/2026 | 09/11/2026 | [MDN – MediaRecorder](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder/isTypeSupported_static) · [S3 – POST policy](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTConstructPolicy.html) |
| Thứ Ba | Theo dõi tệp dưới voices/ tới StartVoiceFunction. Xem cách tạo tên job có tiền tố fm__ và chọn ngôn ngữ vi-VN cho Transcribe Batch. | 10/11/2026 | 10/11/2026 | [Transcribe – Start job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) · [Lambda – S3 events](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html) |
| Thứ Tư | Đọc hai rule EventBridge lọc trạng thái COMPLETED và FAILED. Ghép từng rule với đúng hàm xử lý và kiểm tra nguồn media trước khi cập nhật job. | 11/11/2026 | 11/11/2026 | [EventBridge – Transcribe](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-transcribe.html) · [Transcribe – Get job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_GetTranscriptionJob.html) · [EventBridge – Event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) |
| Thứ Năm | Lần theo đường dẫn JSON trong transcripts/ và bước lấy văn bản. Xem cách xử lý câu có nhiều số tiền trước khi trả nháp cho người dùng. | 12/11/2026 | 12/11/2026 | [Transcribe – Data formats](https://docs.aws.amazon.com/transcribe/latest/dg/how-input.html) · [Bedrock – Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Thứ Sáu | Xem cách trình duyệt hẹn lần kiểm tra trạng thái tiếp theo. Chọn thời điểm S3 nhận tệp và thời điểm API trả PREVIEW để đo thời gian chờ với mẫu WebM tổng hợp. | 13/11/2026 | 13/11/2026 | [MDN – setTimeout](https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout) · [Transcribe – Get job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_GetTranscriptionJob.html) |

### Kết quả đạt được tuần 20:

* Em tách được lỗi phiên âm khỏi lỗi phân tích số tiền. Nếu đã có transcript, em sẽ đối chiếu câu chữ trước khi xem bước trích xuất bằng Bedrock.
* Em biết hết thời gian hỏi trạng thái trên giao diện vẫn có thể còn job chạy ở nền. Kiểm tra lại job cũ giúp em tránh tải tệp thêm một lần.
* Em sẽ ghi rõ thời gian từ S3 đến bản nháp bao gồm nhiều chặng. Mẫu WebM tổng hợp chưa cho biết micro điện thoại hoạt động thế nào khi có tiếng ồn.
