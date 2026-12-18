---
title: "Blog 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

# Database Branching trên Amazon Aurora PostgreSQL – Khi cơ sở dữ liệu cũng có thể phân nhánh như Git

[Xem bài đăng gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2372224346875857)

Sáng thứ Hai, An đổi tên cột discount thành discount_amount trên database test dùng chung. Mười phút sau, Bình sửa xong chức năng xuất Excel, mở báo cáo doanh thu thì gặp lỗi “column discount does not exist”.

Hai bạn làm trên hai nhánh Git khác nhau. Cả hai lại đang dùng chung một schema.

Đây là một tình huống giả định. Nếu phải chuẩn bị demo vào chiều hôm đó, mình sẽ muốn Bình có chỗ chạy báo cáo ngay, còn An vẫn tiếp tục thử thay đổi cấu trúc bảng mà không phải chờ cả nhóm dùng xong database.

## 1. Database Branching là gì?

Ngày 2/12/2026, AWS công bố bản preview của Database Branching trên Amazon Aurora PostgreSQL. Từ một cụm nguồn, nhóm có thể tạo các nhánh có endpoint đọc ghi riêng. Mỗi nhánh khởi đầu với dữ liệu của nguồn tại thời điểm tạo.

An có thể tạo một nhánh để thử migration. Bình tạo nhánh khác để kiểm tra xuất báo cáo. Nếu An đổi tên cột trên nhánh của mình, truy vấn của Bình vẫn đọc được tên cũ.

Hình 1 là hộp thoại Create branch trong tài liệu AWS. Ngoài tên nhánh, có hai thông tin mình sẽ xem trước khi tạo là giới hạn năng lực xử lý theo ACU và thời gian tồn tại (TTL).

![Hình 1. Tạo nhánh Aurora PostgreSQL](../../../images/3-BlogsPosted/blog-3/01-Create-Branch.png)

*Hộp thoại Create branch cho thấy cấu hình năng lực tính toán và thời hạn TTL. [Amazon Web Services](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-getting-started.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

## 2. Database Branching hoạt động như thế nào?

Nếu database có vài trăm GB, mỗi lần mở pull request lại phải chép từng ấy dữ liệu sao?

Aurora tách phần chạy truy vấn khỏi phần lưu trữ. Mỗi nhánh có tài nguyên tính toán Aurora Serverless riêng, ngay cả khi cụm nguồn dùng instance provisioned. Ở lớp lưu trữ, cơ chế copy-on-write cho phép nguồn và nhánh cùng tham chiếu tới những trang chưa thay đổi.

Ba sơ đồ tiếp theo trích từ tài liệu Aurora Cloning. Mình dùng hai volume A và B trong ví dụ của AWS để giải thích copy-on-write. Giao diện tạo branch nằm ở Hình 1.

Hình 2 cho thấy trạng thái ban đầu. A và B cùng tham chiếu tới các trang 1, 2, 3, 4. Khi Bình đọc báo cáo, truy vấn có thể cần nhiều CPU dù không cần tạo bản riêng của cả bảng.

![Hình 2. Aurora Cloning khi vừa tạo bản sao](../../../images/3-BlogsPosted/blog-3/02-Chia-se-trang.png)

*A và B cùng tham chiếu bốn trang dữ liệu. [Amazon Web Services](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

Ở Hình 3, A sửa trang 1 và dùng phiên bản 1[A]. B tiếp tục đọc trang 1 ban đầu. Vì thế, dữ liệu vừa được sửa ở A không làm thay đổi kết quả mà B đang kiểm tra.

![Hình 3. Aurora Cloning khi A sửa trang 1](../../../images/3-BlogsPosted/blog-3/03-A-ghi.png)

*A dùng trang 1[A], B vẫn trỏ tới trang 1 cũ. [Amazon Web Services](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

Đến Hình 4, B ghi vào trang 4 và dùng phiên bản 4[B]. A vẫn giữ trang 4 cũ. Hai bên tiếp tục chia sẻ trang 2 và 3 vì chưa bên nào sửa chúng.

![Hình 4. Aurora Cloning khi B sửa trang 4](../../../images/3-BlogsPosted/blog-3/04-B-ghi.png)

*B dùng trang 4[B]. Hai bên vẫn chia sẻ trang 2 và 3. [Amazon Web Services](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

## 3. Database Branching khác gì với Git Branch, Snapshot và Aurora Cloning?

Điểm mình dễ nhầm nhất nằm ở chữ “merge”. Với Git, nhóm review rồi hợp nhất mã nguồn, bao gồm các file migration mô tả cách thay đổi database. Khi hợp nhất mã, dữ liệu đã chỉnh sửa trên một nhánh Aurora vẫn nằm ở nhánh đó.

- Snapshot lưu trạng thái tại một mốc xác định. Có thể khôi phục từ mốc đó thành một cụm mới để chạy lại cùng bộ kiểm thử.
- Aurora Cloning tạo một cụm riêng dùng cơ chế copy-on-write. Nhóm quản lý vòng đời cụm clone.
- Database Branching cho phép cấp nhanh một môi trường đọc ghi riêng với thời hạn tự xóa, phù hợp với vòng đời một pull request.

Giả sử An phát hiện 17 đơn hàng cũ lưu mức giảm giá dưới dạng chuỗi rỗng. An sửa tay cả 17 dòng, đổi kiểu cột thành công và gửi pull request chỉ chứa lệnh đổi kiểu dữ liệu.

Merge xong, 17 dòng bên nguồn vẫn y nguyên. Những lần sửa tay trên database branch không tự đi theo mã nguồn. Quy tắc xử lý chuỗi rỗng phải có trong migration hoặc một bước làm sạch dữ liệu có thể chạy lại.

## 4. Ứng dụng Database Branching trong quy trình CI/CD

Với tình huống này, mình sẽ cho hệ thống kiểm thử tự động tạo một nhánh từ cụm dữ liệu mẫu khi có pull request. AWS hỗ trợ tạo nhánh qua API và CLI. Khi nhánh sẵn sàng, pipeline truyền endpoint cho riêng lần chạy đó. Nếu địa chỉ trống hoặc trùng địa chỉ nguồn, job phải dừng trước khi ghi.

Mình sẽ nhờ một bạn khác thử lại chỉ với những gì có trong Git. Pipeline tạo nhánh sạch từ bộ dữ liệu mẫu có đủ 17 dòng lỗi, chạy migration rồi đối chiếu số đơn, tổng tiền theo ngày và giá trị giảm của từng dòng với kết quả mong đợi. Mình muốn kiểm tra cả trường hợp lệnh chạy thành công nhưng vô tình biến “chưa biết mức giảm” thành “giảm 0 đồng”. Hai giá trị đó có thể cho ra cùng tổng tiền nhưng mang ý nghĩa khác nhau.

Vẫn còn một lỗi mà hai nhánh riêng có thể bỏ sót. An kiểm tra đặt hàng trên schema mới, Bình kiểm tra Excel trên schema cũ. Cả hai đều đạt. Chỉ khi chạy báo cáo của Bình trên schema của An thì lỗi đầu bài mới xuất hiện lại. Nhóm vẫn cần một lần kiểm thử chung trước khi phát hành.

Vì thế, mình sẽ có thêm một lượt chạy trên phiên bản đã ghép thay đổi của hai bạn. Sau khi lưu kết quả và phiên bản migration, pipeline xóa nhánh kể cả khi kiểm thử thất bại. TTL là phương án dự phòng nếu pipeline dừng giữa chừng.

## 5. Những lợi ích và hạn chế cần lưu ý

Ở thời điểm công bố, bản preview hỗ trợ Aurora PostgreSQL từ phiên bản 17 tại Ohio, Frankfurt và Mumbai. Mỗi nhánh chỉ có một instance và thiếu failover Multi-AZ. Mình vẫn sẽ dành việc thử chuyển đổi dự phòng cho môi trường có kiến trúc tương ứng.

TTL có thể đặt từ 1 giờ đến 90 ngày. Vì nhánh không có sao lưu tự động, nhóm cần lưu truy vấn và dữ liệu kiểm thử trước khi nhánh hết hạn.

AWS không thu phụ phí riêng cho thao tác phân nhánh. Nhóm trả cho tài nguyên Serverless đã dùng và phần dữ liệu thay đổi. Một nhánh sửa vài dòng và một nhánh cập nhật gần hết bảng có thể tốn chi phí rất khác nhau dù tồn tại cùng hai giờ.

Theo tài liệu AWS, branch kế thừa người dùng, vai trò và cả chính sách che dữ liệu động của nguồn. Nếu nguồn chưa có chính sách phù hợp, tạo nhánh riêng vẫn có thể để lộ thông tin khách hàng.

Với đồ án bán hàng, mình sẽ dùng tên, số điện thoại, email và địa chỉ giả ngay từ đầu. Có một cột mình dễ bỏ qua nhất là ghi chú giao hàng. Chỉ cần một câu “gọi cho chị mình theo số…” là số điện thoại thật lại xuất hiện ở đó. Mình muốn thử đăng nhập bằng đúng tài khoản chạy test rồi xem cả file Excel mà Bình xuất ra.

## 6. Góc nhìn cá nhân

Nếu review thay đổi của An, mình sẽ tìm chữ discount ở cả câu SQL xuất Excel, tác vụ tổng hợp doanh thu cuối ngày và phần tính tiền hoàn trả. Chỗ khiến mình lo nhất lại là tác vụ cuối ngày. Nhóm có thể bấm thử hết các màn hình vào buổi sáng mà vẫn phải đợi đến tối mới biết báo cáo đã hỏng. Mình sẽ cho chạy thử tác vụ đó ngay trên nhánh của An.

Nếu cả nhóm chỉ đang làm giao diện, mình thấy một bộ dữ liệu giả nhỏ là đủ. Lúc mình muốn có branch riêng nhất là ngay trước buổi demo, khi một bạn cần thử chuyển kiểu dữ liệu còn bạn khác cần giữ bản ổn định để trình bày. Đến lúc đó, mình muốn người làm migration có thể xóa môi trường thử đi, tạo lại và chỉ cho cả nhóm thấy chính xác điều gì đã thay đổi.

Khi cho AI agent thử thay đổi database, mình cũng muốn nhận lại file migration và bài kiểm thử để nhóm có thể chạy lại trên một nhánh sạch.

## 7. Kết luận

Đến buổi demo, mình vẫn muốn An và Bình cùng mở file Excel trên phiên bản mới để kiểm tra cột vừa đổi tên có làm hỏng báo cáo hay không.

Trong đồ án nhóm, mọi người muốn thử thay đổi nào trên một nhánh riêng trước buổi demo?

## Tài liệu tham khảo

- [Announcing database branching for Amazon Aurora PostgreSQL (Preview) - AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/)
- [How database branches work - Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-how-it-works.html)
- [Branch capabilities, limitations, and quotas - Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-limitations.html)
- [Cloning a volume for an Amazon Aurora DB cluster - Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html)
- [Getting started with database branches - Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-getting-started.html)
- [Restoring from a DB cluster snapshot - Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-restore-snapshot.html)
- [Amazon Aurora Pricing](https://aws.amazon.com/rds/aurora/pricing/)
- [AWS helps agents do more with your data | AWS News Blog](https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/)
