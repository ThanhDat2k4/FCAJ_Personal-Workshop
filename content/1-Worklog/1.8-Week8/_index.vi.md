---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* **[Đề xuất — cần xác nhận]** Mô tả dữ liệu theo table, item và attribute.
* Chọn khóa dựa trên câu hỏi ứng dụng cần trả lời.
* So sánh chi phí đọc của các cách tìm dữ liệu.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Các đầu việc và nguồn dưới đây là gợi ý để em đối chiếu với lịch thực tế.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Đọc ví dụ bảng Music. Xác định thông tin nào mô tả một bài hát và tổ hợp nào phân biệt hai bài của cùng nghệ sĩ. | 17/08/2026 | 17/08/2026 | [DynamoDB](https://000060.awsfcaj.com/vi/1-introduce/1.1-corecomponentsofamazondynamodb/) · [Primary key](https://000060.awsfcaj.com/vi/1-introduce/1.2-primarykey/) |
| Thứ Ba | Lần theo thao tác thêm một bài hát và sửa thông tin album. So sánh các trường dùng để tìm đúng item với trường cần thay đổi. | 18/08/2026 | 18/08/2026 | [PutItem](https://000060.awsfcaj.com/vi/2-prerequiste/2.1-useawsmanagementconsole/2.1.3-writedata/) · [UpdateItem](https://000060.awsfcaj.com/vi/2-prerequiste/2.1-useawsmanagementconsole/2.1.5-updatedata/) |
| Thứ Tư | Đọc ví dụ Query theo nghệ sĩ rồi thu hẹp theo tên bài hát. So sánh với Scan có bộ lọc khi chỉ cần một phần nhỏ của bảng. | 19/08/2026 | 19/08/2026 | [Query](https://000060.awsfcaj.com/vi/2-prerequiste/2.1-useawsmanagementconsole/2.1.6-querydata/) · [Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · [Query & Scan](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-query-scan.html) |
| Thứ Năm | Xét câu hỏi tìm theo tên album khi chưa biết nghệ sĩ. Đọc cách truy vấn qua chỉ mục phụ và cân nhắc phần dữ liệu phải lưu thêm. | 20/08/2026 | 20/08/2026 | [GSI](https://000060.awsfcaj.com/vi/2-prerequiste/2.1-useawsmanagementconsole/2.1.8-querytheglobalsecondaryindex/) · [Secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) |
| Thứ Sáu | Thử trên giấy một bảng chi tiêu với mã người dùng và chuỗi ngày kèm mã giao dịch. Viết điều kiện cho một tháng, rồi so sánh hai chế độ dung lượng khi số lượt ghi thay đổi. | 21/08/2026 | 21/08/2026 | [Primary key](https://000060.awsfcaj.com/vi/1-introduce/1.2-primarykey/) · [Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · [Capacity modes](https://000060.awsfcaj.com/vi/1-introduce/1.6-readwritecapacitymode/) |

### Kết quả đạt được tuần 8:

* **[Đề xuất — cần xác nhận]** Em phân biệt được partition key dùng để nhóm các mục cùng giá trị khóa và sort key dùng để sắp xếp, phân biệt từng mục trong nhóm.
* Với bài toán như FinMate AI, em có thể chọn mã người dùng làm partition key và dạng 2026-08-17#A01 làm sort key. Điều kiện begins_with trên tiền tố 2026-08 giúp lấy giao dịch tháng 8 của riêng người đó.
* Em biết bộ lọc của Scan chỉ loại bớt kết quả sau khi đọc. Nếu một kiểu tra cứu khác xuất hiện thường xuyên, em sẽ cân nhắc thêm chỉ mục và tính cả chi phí ghi.
