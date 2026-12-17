---
title : "Lab 8 · Nhập bằng văn bản"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.4.2 </b> "
---

# Kiểm tra trước khi lưu · 7 phút

1. Với tài khoản A ở Lab 7, mở Network, nhập **“Ăn sáng 12 nghìn, gửi xe 8 nghìn”**. Tìm `POST /expenses/text`, mã 201 và job trả về. Khóa `Idempotency-Key` gắn với lần gửi này. Nếu yêu cầu cùng khóa đã hoàn tất, API trả lại job cũ.
2. Kiểm tra ngày, danh mục và hai số tiền 12.000, 8.000 đồng. Đối chiếu `JOB#` ở trạng thái `PREVIEW` trong DynamoDB. Bỏ nháp lần đầu. `POST /jobs/{jobId}/discard` phải chuyển job sang `DISCARDED` và tổng chi vẫn bằng 0.
3. Tạo lượt nhập mới, sửa nháp nếu cần và xác nhận một lần. Kiểm tra `POST /jobs/{jobId}/confirm` trả 201, có đúng hai dòng chi, tổng 20.000 đồng và chênh lệch 100.000 đồng. Tải lại trang để đối chiếu.
4. Nếu gặp 409, đọc lại job trước khi thao tác. Kiểm tra 429 với hạn mức 30 job AI mỗi ngày cho từng người. Không cần dùng hết hạn mức để thử.

<!-- S12 text preview | S13 confirmed expenses -->

#### Tài liệu tham khảo

[Bedrock – Inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html) · [DynamoDB – Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)

---

[Workshop](../../) · Tiếp theo → [Lab 9–10 · Hóa đơn và giọng nói](../../5.4-frontend-and-features/5.4.3-receipt-and-voice/)
