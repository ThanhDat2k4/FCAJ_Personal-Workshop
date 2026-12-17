---
title : "Xử lý sự cố"
date : 2024-01-01 
weight : 1
chapter : false
pre : " <b> 5.5.1 </b> "
---

# Khoanh vùng lỗi theo bước

Đây là các tình huống để chẩn đoán khi làm lại bài. Trước khi thử lại một thao tác ghi, hãy kiểm tra trạng thái hiện tại để tránh ghi trùng.

| Dấu hiệu | Kiểm tra đầu tiên | Cách xử lý và xác minh |
|---|---|---|
| AccessDenied | STS, vùng và action bị từ chối | Xin đúng quyền còn thiếu, kiểm tra lại change set. |
| Rollback | CloudFormation Events, bucket trùng tên | Sửa nguyên nhân đầu tiên. Chỉ dọn stack lab thất bại theo [Dọn dẹp tài nguyên](../../5.6-resource-cleanup/). |
| 401 | Token hết hạn hoặc sai user pool | So Outputs, đăng nhập lại và thử GET /me. |
| CORS | Kiểm tra hostname của yêu cầu lỗi | So origin với AppOrigin và OPTIONS. Với S3, xem CORS của bucket. |
| 409 | Job đã xác nhận hoặc version cũ | Đọc lại job hay dòng chi, so giá trị mới trước khi sửa. |
| AI_PARSE_ERROR | Tiền, ngày hoặc cấu trúc JSON | Sau tối đa ba lượt phân tích, thử câu rõ số tiền hoặc nhập tay. |
| S3 403 | Thời hạn, MIME, kích thước và các trường POST | Xin form mới khi hết hạn, kiểm tra 204 và job. |
| OCR sai | So tổng với các dòng hàng | Dùng ảnh rõ, sửa hoặc bỏ nháp trước khi lưu. |
| Ghi âm chờ lâu | Transcribe job và FailureReason | So rule, quyền đọc S3, log hàm đích rồi đọc lại job. |
| Thiếu email | Phân biệt hai topic SNS | Kiểm tra Confirmed, bộ lọc, điều kiện gửi và thư rác. |
| Giao diện cũ | Kiểm tra phiên bản bundle | Đối chiếu bản build, cập nhật service worker và mở cửa sổ riêng tư. |

#### Tài liệu tham khảo

[API Gateway – CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html) · [EventBridge – Transcribe](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-transcribe.html) · [SNS – Message filtering](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html)

---

[Workshop](../../) · Tiếp theo → [Chi phí và đánh giá kiến trúc](../../5.5-testing-and-monitoring/5.5.2-cost-and-well-architected/)
