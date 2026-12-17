---
title : "Lab 7 · Thu chi thủ công"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.4.1 </b> "
---

# Tạo dữ liệu đối chứng · 9 phút

1. Dùng giao diện Lab 5 hoặc 6. Đăng ký bằng hộp thư thử A, nhập mã xác minh rồi đăng nhập bằng mật khẩu. Trong Cognito → Users, kiểm tra trạng thái Confirmed. Trong Network, `GET /me` cần trả 200. Nếu chưa nhận mã, kiểm tra thư rác và đúng user pool trước khi yêu cầu gửi lại.
2. Bắt đầu với tháng hiện tại chưa có giao dịch. Ghi khoản thu 120.000 đồng và đặt ngân sách 25.000 đồng. Thêm danh mục thử, ghi chi 3.000 đồng không kèm ảnh và sửa thành 4.000 đồng. Tải lại trang để kiểm tra giá trị mới.
3. Khi xóa danh mục tự tạo, chọn danh mục đích (`moveTo`). Kiểm tra khoản chi chuyển sang đó rồi xóa khoản chi thử. Trong DynamoDB → Explore items, Query theo PK của A. Đối chiếu tổng thu 120.000 đồng và chi bằng 0 trên màn hình.
4. Dùng cửa sổ riêng tư với tài khoản thử B. Danh sách của B phải trống. Quay lại A cho các bài còn lại. Nếu hai bên thấy cùng dữ liệu, dừng thử và kiểm tra phiên đăng nhập cùng `sub`.

<!-- S11 baseline account A -->

<figure align="center">
  <a href="../../../../images/5-Workshop/5.4.1-Manual-Transactions/manual-entry.png"><img src="../../../../images/5-Workshop/5.4.1-Manual-Transactions/manual-entry.png" alt="Biểu mẫu thêm khoản chi trước khi nhập dữ liệu và lưu." width="1000" loading="lazy"></a>
  <figcaption><em>Biểu mẫu thêm khoản chi trước khi nhập dữ liệu và lưu.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../../images/5-Workshop/5.4.1-Manual-Transactions/dashboard-totals.png"><img src="../../../../images/5-Workshop/5.4.1-Manual-Transactions/dashboard-totals.png" alt="Ba chỉ số dùng để đối chiếu thu chi trong kỳ. Em đã che số tiền trên tài khoản." width="1000" loading="lazy"></a>
  <figcaption><em>Ba chỉ số dùng để đối chiếu thu chi trong kỳ. Em đã che số tiền trên tài khoản.</em></figcaption>
</figure>

#### Tài liệu tham khảo

[Amplify – Sign up](https://docs.amplify.aws/react/frontend/auth/sign-up/) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [DynamoDB – Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html)

---

[Workshop](../../) · Tiếp theo → [Lab 8 · Nhập bằng văn bản](../../5.4-frontend-and-features/5.4.2-ai-text-input/)
