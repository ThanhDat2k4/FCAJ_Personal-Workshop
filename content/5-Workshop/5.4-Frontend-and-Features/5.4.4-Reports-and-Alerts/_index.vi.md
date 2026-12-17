---
title : "Lab 11 · Báo cáo và cảnh báo"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4.4 </b> "
---

# Kiểm tra ngân sách và lịch gửi · 13 phút

1. Sau Lab 10, mở tháng đang thử. Với 20.000 đồng chi trên 25.000 đồng ngân sách, kiểm tra thông báo 80%. Thêm 5.000 đồng chi thủ công để chạm 100%. Tải lại và kiểm tra từng mốc chỉ xuất hiện một lần trong kỳ.
2. So sánh `GET /summary` với `GET /export` của cùng tháng. Mở CSV UTF-8 BOM, kiểm tra dấu tiếng Việt và ba khoản chi. Chênh lệch kỳ này là 95.000 đồng. Đây là thu trừ chi trong sổ. Python tính số liệu và dự báo, AI hỗ trợ diễn giải báo cáo tuần.
3. Xem `GET /trends/weekly`. Biểu đồ cột chồng mặc định có 8 tuần, cho phép 1–12 tuần trọn vẹn từ thứ Hai đến Chủ nhật. Giao dịch hôm nay có thể chưa nằm trên biểu đồ.
4. Bật tùy chọn báo cáo và nhắc trong hồ sơ. Nếu dùng email, xác nhận thư SNS và kiểm tra subscription của `AlertTopic` lọc theo `userId`. Thông báo trong ứng dụng và thư đến là hai kết quả cần kiểm tra riêng.
5. Trong Scheduler → Schedules, kiểm tra múi giờ `Asia/Ho_Chi_Minh`. Báo cáo tuần chạy Chủ nhật 20 giờ nên có thể thiếu giao dịch muộn hơn. Nhắc lúc 21 giờ mỗi ngày chỉ dành cho người đủ điều kiện chưa ghi thu hay chi. Có thể dùng B làm đối chứng nếu bật nhắc và để sổ trống.

Không cần chờ đến cuối tuần. Nếu chưa đến lịch, chỉ ghi nhận cấu hình. Khi có lượt chạy, đối chiếu log, bản ghi thông báo và hộp thư trước khi kết luận.

<!-- S19 budget and summary | S20 Scheduler | S21 SNS -->

<figure align="center">
  <a href="../../../../images/5-Workshop/5.4.4-Reports-and-Alerts/schedules.png"><img src="../../../../images/5-Workshop/5.4.4-Reports-and-Alerts/schedules.png" alt="Hai lịch riêng cho lời nhắc hằng ngày và báo cáo tuần trong CloudFormation." width="1000" loading="lazy"></a>
  <figcaption><em>Hai lịch riêng cho lời nhắc hằng ngày và báo cáo tuần trong CloudFormation.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../../images/5-Workshop/5.4.4-Reports-and-Alerts/sns-topics.png"><img src="../../../../images/5-Workshop/5.4.4-Reports-and-Alerts/sns-topics.png" alt="AlertTopic dành cho thông báo người dùng. SystemAlarmTopic nhận cảnh báo vận hành." width="1000" loading="lazy"></a>
  <figcaption><em>AlertTopic dành cho thông báo người dùng. SystemAlarmTopic nhận cảnh báo vận hành.</em></figcaption>
</figure>

#### Tài liệu tham khảo

[Scheduler – Cron](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) · [SNS – Filter policies](https://docs.aws.amazon.com/sns/latest/dg/sns-subscription-filter-policies.html)

---

[Workshop](../../) · Tiếp theo → [Kiểm thử và giám sát](../../5.5-testing-and-monitoring/)
