---
title : "Chi phí và đánh giá kiến trúc"
date : 2024-01-01 
weight : 2
chapter : false
pre : " <b> 5.5.2 </b> "
---

# Chi phí nào tăng khi dùng nhiều hơn?

Theo [dự toán dự án](https://github.com/ThanhDat2k4/FinMate-AI/blob/898c4992dcc9c229317dab3170e601c0ff484d0f/docs/cost.md) tại Singapore tháng 11/2026, tổng khoảng **13,05 USD/tháng** trước thuế. Đây là mô hình sử dụng theo tháng. Chi phí một lần làm lab phụ thuộc số lượt gọi và thời gian giữ tài nguyên.

| Dịch vụ và giả định | USD/tháng |
|---|---:|
| Textract · 1.000 trang | 10.00000 |
| Transcribe · 125 phút | 0.75000 |
| API Gateway | 0.10625 |
| Cognito | 0.00000 |
| Lambda | 0.21934 |
| Bedrock | 0.74358 |
| S3 | 0.04870 |
| DynamoDB | 0.03135 |
| CloudWatch | 0.85000 |
| EventBridge, SNS, truyền dữ liệu ra | 0.00000 |
| Amplify Hosting · 2 GB | 0.30000 |

Năm dòng đầu khoảng 11,08 USD, dịch vụ bổ sung khoảng 1,67 USD và hosting 0,30 USD. Các dòng bằng 0 phụ thuộc hạn mức còn lại. Chưa tính khởi tạo chỉ mục và PITR. Trước khi chạy, cập nhật đơn giá và tải trong [AWS Pricing Calculator](https://calculator.aws/). Sau lab, mở Cost Explorer theo dịch vụ và ngày, lưu ý độ trễ dữ liệu.

<!-- S25 Cost Explorer -->

#### Sáu góc nhìn AWS Well-Architected

| Trụ cột | Quyết định hiện tại | Giới hạn và hướng kiểm tra tiếp |
|---|---|---|
| Vận hành | SAM tái tạo hạ tầng, log 14 ngày. | Alarm chỉ theo dõi một hàm. Nên bổ sung API 5XX và theo dõi job bị kẹt. |
| Bảo mật | JWT, phân vùng theo sub, POST có hạn và S3 riêng tư. | Kiểm tra chéo hai tài khoản và chính sách vùng cho Bedrock. |
| Độ tin cậy | Kiểm tra trạng thái job và version khi ghi. | SNS có thể lỗi sau khi ghi. Cần thử cơ chế gửi bù và diễn tập khôi phục trước khi cam kết thời gian phục hồi. |
| Hiệu năng | Tải thẳng S3, xử lý âm thanh bất đồng bộ, truy vấn theo khóa. | Đo nhiều lần theo kích thước tệp, theo dõi throttling và phân trang. |
| Chi phí | Giới hạn AI theo ngày, DynamoDB theo nhu cầu. | Textract chiếm phần lớn dự toán. Với khoản đơn giản, ưu tiên văn bản thay cho ảnh. |
| Bền vững | Thu nhỏ ảnh, giới hạn ghi âm và tự hết hạn tệp. | Theo dõi byte tải lên và số lần gọi lại trước khi đánh giá mức tiết kiệm. |

#### Tài liệu tham khảo

[AWS Serverless Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) · [Textract – Pricing](https://aws.amazon.com/textract/pricing/) · [Bedrock – Pricing](https://aws.amazon.com/bedrock/pricing/)

---

[Workshop](../../) · Tiếp theo → [Dọn dẹp tài nguyên](../../5.6-resource-cleanup/)
