---
title : "Lab 9–10 · Hóa đơn và giọng nói"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.4.3 </b> "
---

# Theo dõi một tệp từ S3 đến bản nháp

#### Lab 9 · 7 phút · Đọc hóa đơn

1. Giữ phiên A từ Lab 8. Tạo ảnh mẫu có tên cửa hàng giả, ngày hiện tại và tổng 40.000 đồng. Chọn JPEG tối đa 5 MiB. PWA thu cạnh dài về tối đa 2.000 px và tạo JPEG.
2. Mở Network. `POST /upload-url` cấp biểu mẫu có hiệu lực 300 giây. Trình duyệt gửi các trường ký sẵn và tệp bằng POST trực tiếp tới S3. Ghi thời điểm nhận 204. Mã này cho biết S3 đã nhận ảnh.
3. Trong S3 → Objects, tìm `receipts/<sub>/<jobId>.jpg`. Kiểm tra log ReceiptFunction. Textract AnalyzeExpense trích xuất phần tổng hợp và các dòng hàng, sau đó Bedrock chuẩn hóa. Đối chiếu số tiền với ảnh để phát hiện trường hợp cộng trùng tổng và các dòng. Bỏ nháp để giữ số liệu Lab 8.
4. Nếu chưa thấy nháp, xem trạng thái job và kiểm tra sự kiện tiền tố `receipts/` trước khi tải lại.

<!-- S14 S3 receipt | S15 receipt draft -->

<figure align="center">
  <a href="../../../../images/5-Workshop/5.4.3-Receipt-and-Voice/s3-event-notifications.png"><img src="../../../../images/5-Workshop/5.4.3-Receipt-and-Voice/s3-event-notifications.png" alt="S3 chuyển sự kiện tải tệp vào voices/ và receipts/ tới hai hàm Lambda riêng." width="1000" loading="lazy"></a>
  <figcaption><em>S3 chuyển sự kiện tải tệp vào voices/ và receipts/ tới hai hàm Lambda riêng.</em></figcaption>
</figure>

#### Lab 10 · 8 phút · Ghi một câu tiếng Việt

1. Sau khi kiểm tra đường tải tệp ở Lab 9, cấp quyền micro trên localhost hoặc HTTPS. Đọc câu mẫu ở Lab 8 rồi dừng trước 60 giây. Dùng WebM hoặc MP4 tối đa 10 MiB.
2. Từ `voices/<sub>/` trên S3, lần theo StartVoiceFunction đến Transcribe → Transcription jobs. Tìm `fm__<jobId>`, ngôn ngữ `vi-VN`. Khi hoàn tất, kiểm tra `transcripts/<jobId>.json`.
3. Đối chiếu rule EventBridge theo `COMPLETED` hoặc `FAILED` và log của TranscriptFunction hoặc TranscribeFailedFunction tương ứng. Trang job gọi `GET /jobs/{jobId}` khoảng hai giây một lần trong 60 giây. Nếu hết thời gian, đọc lại trạng thái job cũ.
4. Ghi thời gian từ S3 204 đến lần đầu thấy PREVIEW. So sánh hai số tiền với câu đã đọc rồi bỏ nháp. Ảnh và âm thanh có vòng đời 180 ngày, transcript 7 ngày. Bỏ nháp không đảm bảo tệp biến mất ngay.

<!-- S16 Transcribe job | S17 EventBridge rules | S18 voice draft -->

<figure align="center">
  <a href="../../../../images/5-Workshop/5.4.3-Receipt-and-Voice/s3-lifecycle.png"><img src="../../../../images/5-Workshop/5.4.3-Receipt-and-Voice/s3-lifecycle.png" alt="Ba quy tắc tự động hết hạn tệp trong S3 đều đang bật." width="1000" loading="lazy"></a>
  <figcaption><em>Ba quy tắc tự động hết hạn tệp trong S3 đều đang bật.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../../images/5-Workshop/5.4.3-Receipt-and-Voice/transcribe-jobs.png"><img src="../../../../images/5-Workshop/5.4.3-Receipt-and-Voice/transcribe-jobs.png" alt="Các tác vụ phiên âm tiếng Việt hiển thị trạng thái Complete trong Amazon Transcribe." width="1000" loading="lazy"></a>
  <figcaption><em>Các tác vụ phiên âm tiếng Việt hiển thị trạng thái Complete trong Amazon Transcribe.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../../images/5-Workshop/5.4.3-Receipt-and-Voice/transcribe-rules.png"><img src="../../../../images/5-Workshop/5.4.3-Receipt-and-Voice/transcribe-rules.png" alt="Hai rule EventBridge tương ứng với hai kết quả xử lý giọng nói, hoàn tất và thất bại." width="1000" loading="lazy"></a>
  <figcaption><em>Hai rule EventBridge tương ứng với hai kết quả xử lý giọng nói, hoàn tất và thất bại.</em></figcaption>
</figure>

#### Tài liệu tham khảo

[S3 – Presigned POST](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html) · [Textract – AnalyzeExpense](https://docs.aws.amazon.com/textract/latest/APIReference/API_AnalyzeExpense.html) · [Transcribe – Start job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) · [EventBridge – Transcribe](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-transcribe.html)

---

[Workshop](../../) · Tiếp theo → [Lab 11 · Báo cáo và cảnh báo](../../5.4-frontend-and-features/5.4.4-reports-and-alerts/)
