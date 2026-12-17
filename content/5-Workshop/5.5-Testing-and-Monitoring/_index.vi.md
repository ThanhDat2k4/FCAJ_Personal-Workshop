---
title : "Kiểm thử và giám sát"
date : 2024-01-01
weight : 5
chapter : false
pre : " <b> 5.5 </b> "
---

# Đối chiếu thao tác với CloudWatch

#### Theo dõi một yêu cầu

1. Ghi giờ và múi giờ, đường dẫn, mã HTTP và thời điểm thao tác Lab 8. Mở CloudWatch → Logs Insights, chọn `/finmate/finmate-lab` và khoảng thời gian vừa thử. Log dùng chung được giữ 14 ngày.

~~~text
fields @timestamp, @logStream, @requestId, @duration, @maxMemoryUsed
| filter @type = "REPORT"
| sort @timestamp desc
| limit 30
~~~

2. Chọn stream tương ứng TextExpenseFunction, tìm cùng Lambda RequestId trong START, END và REPORT. Đọc Duration và Max Memory Used, so với 256 MiB. Không đồng nhất mã yêu cầu API Gateway với mã Lambda.
3. Trong Metrics → AWS/Lambda → By Function Name, chọn cùng khoảng thời gian. Dùng Sum cho Invocations, Errors và Throttles, Average và Maximum cho Duration. Độ trễ người dùng ở Lab 10 còn gồm xử lý theo lô và thời gian chờ lần hỏi kế tiếp.

<!-- S22 Lambda REPORT | S23 CloudWatch metrics -->

<figure align="center">
  <a href="../../../images/5-Workshop/5.5-Testing-and-Monitoring/daily-reminder-metrics.png"><img src="../../../images/5-Workshop/5.5-Testing-and-Monitoring/daily-reminder-metrics.png" alt="Tab Monitor của DailyReminderFunction hiển thị số lượt gọi, thời gian chạy và lỗi trong một tuần." width="1000" loading="lazy"></a>
  <figcaption><em>Tab Monitor của DailyReminderFunction hiển thị số lượt gọi, thời gian chạy và lỗi trong một tuần.</em></figcaption>
</figure>

#### Phạm vi cảnh báo

Trong Alarms, tìm tên vật lý của `TextErrorsAlarm` qua CloudFormation. Điều kiện là tổng `AWS/Lambda Errors` của riêng TextExpenseFunction từ 1 trong một kỳ 300 giây. Thiếu dữ liệu được xử lý là `notBreaching`. Xem History → Actions và subscription của `SystemAlarmTopic`. Một HTTP 500 do handler chủ động trả về có thể không tăng Errors.

<!-- S24 alarm history -->

<figure align="center">
  <a href="../../../images/5-Workshop/5.5-Testing-and-Monitoring/cloudwatch-alarm.png"><img src="../../../images/5-Workshop/5.5-Testing-and-Monitoring/cloudwatch-alarm.png" alt="CloudWatch hiển thị TextErrorsAlarm ở trạng thái OK tại thời điểm chụp." width="1000" loading="lazy"></a>
  <figcaption><em>CloudWatch hiển thị TextErrorsAlarm ở trạng thái OK tại thời điểm chụp.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../images/5-Workshop/5.5-Testing-and-Monitoring/alarm-resource.png"><img src="../../../images/5-Workshop/5.5-Testing-and-Monitoring/alarm-resource.png" alt="Tài nguyên TextErrorsAlarm trong stack, dùng để tra cứu cấu hình bên CloudWatch." width="1000" loading="lazy"></a>
  <figcaption><em>Tài nguyên TextErrorsAlarm trong stack, dùng để tra cứu cấu hình bên CloudWatch.</em></figcaption>
</figure>

#### Kết quả đã ghi nhận trong hồ sơ dự án

Các dòng dưới đây lấy từ hồ sơ kiểm thử FinMate AI, chương 16 và 20. Khi chạy lại, ghi riêng môi trường, dữ liệu đầu vào, kết quả mong đợi, thực tế và thời điểm.

| Phạm vi | Quan sát | Giới hạn |
|---|---|---|
| Cục bộ | 76 ca pytest đạt trong 85,37 giây. Vite build, SAM lint và build đạt trong đợt bàn giao. | Không đo chất lượng mô hình. |
| Giả lập | Xác nhận lặp không nhân đôi chi. PATCH phiên bản cũ trả 409. Hai mốc ngân sách không gửi lặp. | SNS giả lập không gửi thư thật. |
| API trên AWS | Thu 120.000 đồng, chi 30.000 đồng, còn 90.000 đồng. `weeks=13` trả 400. | Bộ dữ liệu khác Lab 8. |
| S3 → PREVIEW | JPEG mẫu 40.000 đồng sau 6,2 giây. WebM tổng hợp 12.000 và 8.000 đồng sau 16,6 giây. | Hai quan sát đơn lẻ, chưa đủ tính p95. |
| 07–13/12/2026, giờ Việt Nam | Hàm nhắc chạy 7 lần, hàm tuần 1 lần, cả hai có 0 Errors. | Không suy ra số thư đã nhận. |
| 30/11/2026, 22:34 giờ Việt Nam | Đặt trạng thái thủ công bằng SetAlarmState, action thành công và đã nhận thư. | Chỉ xác minh tuyến gửi cảnh báo. |

Cần kiểm tra thêm trên thiết bị thật với OTP, khôi phục mật khẩu, camera, HEIC, micro có tiếng nền và câu thiếu số tiền. Khi lưu minh chứng, che email, tài khoản AWS, JWT, mã OTP, khóa ký và nội dung tài chính.

- [Xử lý sự cố](../5.5-testing-and-monitoring/5.5.1-troubleshooting/)
- [Chi phí và đánh giá kiến trúc](../5.5-testing-and-monitoring/5.5.2-cost-and-well-architected/)

#### Tài liệu tham khảo

[Lambda – Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) · [Lambda – Metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) · [CloudWatch – SetAlarmState](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_SetAlarmState.html)

---

[Workshop](../) · Tiếp theo → [Xử lý sự cố](../5.5-testing-and-monitoring/5.5.1-troubleshooting/)
