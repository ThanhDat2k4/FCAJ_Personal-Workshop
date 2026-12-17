---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# FinMate AI
#### Tổng quan

Cuối ngày, em thường nhớ mình đã ăn sáng và gửi xe nhưng lại quên ghi từng khoản. Với FinMate AI, em có thể nhập cả hai trong một câu, kiểm tra số tiền rồi mới lưu. Đó cũng là cách em kiểm tra ứng dụng trong workshop này.

Thử nhập **“Ăn sáng 12 nghìn, gửi xe 8 nghìn”**. Nếu hai dòng nháp đúng, sau khi xác nhận, tổng chi phải tăng đúng 20.000 đồng. Nếu bỏ nháp, tổng chi phải giữ nguyên. Bạn sẽ theo dõi cả hai trường hợp từ trình duyệt đến DynamoDB.

#### Lộ trình thực hành

Dự kiến 90 phút cho 11 bài, chưa tính thời gian cài công cụ, chờ AWS cấp tài nguyên hay chờ lịch chạy. Bạn có thể dùng localhost và bỏ qua phần đưa giao diện lên Amplify. Đọc dự toán trước khi tạo stack.

1. [Kiến trúc và luồng dữ liệu](./5.1-architecture/)
2. [Điều kiện tiên quyết](./5.2-prerequisites/)
3. [Chuẩn bị mã nguồn](./5.3-backend-deployment/) · [Lab 3 · Triển khai SAM](./5.3-backend-deployment/5.3.1-sam-deployment/) · [Lab 4 · Kiểm kê tài nguyên](./5.3-backend-deployment/5.3.2-resource-verification/)
4. [Giao diện và bản demo](./5.4-frontend-and-features/) · [Lab 7 · Thu chi thủ công](./5.4-frontend-and-features/5.4.1-manual-transactions/) · [Lab 8 · Nhập bằng văn bản](./5.4-frontend-and-features/5.4.2-ai-text-input/) · [Lab 9–10 · Hóa đơn và giọng nói](./5.4-frontend-and-features/5.4.3-receipt-and-voice/) · [Lab 11 · Báo cáo và cảnh báo](./5.4-frontend-and-features/5.4.4-reports-and-alerts/)
5. [Kiểm thử và giám sát](./5.5-testing-and-monitoring/) · [Xử lý sự cố](./5.5-testing-and-monitoring/5.5.1-troubleshooting/) · [Chi phí và đánh giá kiến trúc](./5.5-testing-and-monitoring/5.5.2-cost-and-well-architected/)
6. [Dọn dẹp tài nguyên](./5.6-resource-cleanup/)

#### Xem thử sản phẩm

[Mở FinMate AI](https://production.d2bw882qh0vi8h.amplifyapp.com/) · [Mã nguồn dùng trong bài](https://github.com/ThanhDat2k4/FinMate-AI/tree/898c4992dcc9c229317dab3170e601c0ff484d0f)

Để trình diễn, dùng tài khoản thử và dữ liệu giả. Mở tổng quan, nhập câu mẫu, cho thấy tổng chi trước và sau xác nhận, rồi mở báo cáo tháng. Chỉ thử lỗi và dọn tài nguyên trên stack riêng.

<!-- VIDEO: FinMate AI walkthrough, demo account, hide email and tokens -->
