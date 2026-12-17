---
title: "Worklog Tuần 21"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.21. </b> "
---

### Mục tiêu tuần 21:

* Giữ dữ liệu nhất quán giữa màn hình nhập và sổ.
* Kiểm tra cách nhóm giao dịch theo tháng và tuần.
* Xác định thao tác nào còn dùng được khi mất mạng.

### Các công việc cần triển khai trong tuần này:

**[Đề xuất — cần xác nhận]** Ngày tham dự sự kiện đã xác nhận. Các ngày làm dự án là lịch dự kiến để đối chiếu.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Tìm hiểu cách tích hợp Tailwind CSS với Vite. Theo dõi cách React chia sẻ trạng thái phiên, chuyển màn hình và làm mới sổ sau khi lưu. | 16/11/2026 | 16/11/2026 | [Vite – Build](https://vite.dev/guide/build.html) · [Tailwind CSS – Vite](https://tailwindcss.com/docs/installation/using-vite) · [React – Shared state](https://react.dev/learn/sharing-state-between-components) |
| Thứ Ba | So sánh bộ lọc trong lịch sử với số liệu trên Dashboard. Tính thử chênh lệch khi thu 120.000 đồng và chi 20.000 đồng trong ví dụ minh họa. | 17/11/2026 | 17/11/2026 | [React – Shared state](https://react.dev/learn/sharing-state-between-components) · [DynamoDB – Query filters](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.FilterExpression.html) |
| Thứ Tư | Đọc công thức dự báo tháng và xác định lúc làm tròn. Kiểm tra cách xử lý khi tháng trước không có khoản chi để làm mẫu số. | 18/11/2026 | 18/11/2026 | [Python – Decimal](https://docs.python.org/3.12/library/decimal.html) · [Python – Calendar](https://docs.python.org/3.12/library/calendar.html) |
| Thứ Năm | Lần theo dữ liệu từ GET /trends/weekly tới biểu đồ cột chồng Recharts. Đối chiếu tuần trống, tuần chưa kết thúc và giao dịch sát nửa đêm Chủ nhật. | 19/11/2026 | 19/11/2026 | [Recharts – Stacked bars](https://recharts.github.io/examples/StackedBarChartWithHorizontalLine/) · [Python – datetime](https://docs.python.org/3.12/library/datetime.html) · [DynamoDB – Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Thứ Sáu | Rà cách xuất CSV UTF-8 có BOM và bảo vệ ô bắt đầu bằng ký tự công thức. Tách vai trò của service worker khỏi hàng đợi IndexedDB khi kết nối bị gián đoạn. | 20/11/2026 | 20/11/2026 | [Python – CSV](https://docs.python.org/3.12/library/csv.html) · [MDN – IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Using_IndexedDB) · [MDN – Service workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers) |
| Thứ Bảy | Em tham dự AWS Student Community Day Vietnam 2026 tại Bitexco. Từ các chia sẻ của Student Builders, em rút ra cách giới thiệu một dự án sinh viên bằng một ví dụ nhỏ trước khi đi sâu vào công nghệ. | 21/11/2026 | 21/11/2026 | [Event 5](../../4-eventparticipated/4.5-event5/) |

### Kết quả đạt được tuần 21:

* Em tính được chênh lệch 100.000 đồng trong ví dụ. Con số này phản ánh dòng tiền của kỳ đang xem và không thể dùng để suy ra số dư ngân hàng.
* Em giữ tuần trống trên biểu đồ để trục thời gian liền mạch và loại tuần chưa kết thúc khỏi phép tính trung bình.
* Nếu mất phản hồi khi lưu tay, em sẽ kiểm tra lịch sử trước khi gửi lại. Hàng đợi lưu được thao tác đang chờ nhưng lần gửi đầu có thể đã tới máy chủ.
