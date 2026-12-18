---
title: "Blog 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

# Triển khai ứng dụng Serverless đa vùng với AWS Lambda Web Functions – Kiến trúc Multi-Region hoạt động như thế nào?

[Xem bài đăng gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2370528420378783)

Trên cùng một trang sản phẩm có hai nút “Xem bảng kích cỡ” và “Mua ngay”. Mình sẽ chọn nút đầu để thử triển khai đa vùng trước.

Giả sử cửa hàng có ứng dụng và cơ sở dữ liệu ở Bắc Virginia. Khách ở Nhật phải chờ mỗi lần trình duyệt gọi API sang Mỹ. Khi AWS công bố Lambda Web Functions vào ngày 12/10/2026, điều khiến mình tò mò là chuyện gì xảy ra nếu đưa phần xử lý HTTP đến gần khách hơn nhưng vẫn giữ dữ liệu ở Mỹ.

## 1. AWS Lambda Web Functions là gì?

AWS công bố Lambda Web Functions ngày 12/10/2026. Ứng dụng có thể chạy một HTTP server bằng framework quen thuộc. Một môi trường thực thi đã sẵn sàng có thể xử lý nhiều yêu cầu đồng thời. Với một website bán hàng, đó có thể là các yêu cầu xem sản phẩm, tra kích cỡ hoặc thêm vào giỏ.

Khi đọc tài liệu, mình thấy dễ hình dung hơn nếu tách ba khái niệm. Web Function là ứng dụng được quản lý trên Lambda. Revision cố định mã và cấu hình của một phiên bản. Endpoint là nơi nhận yêu cầu và quyết định phiên bản nào sẽ phục vụ yêu cầu đó.

## 2. Tại sao cần triển khai ứng dụng Multi-Region?

Giả sử khách ở Nhật mở liên tiếp năm trang sản phẩm. Nếu mỗi trang phải chờ một API ở Mỹ trả lời, độ trễ mạng sẽ xuất hiện nhiều lần trong một phiên mua sắm. Một bản ứng dụng tại Tokyo có thể rút ngắn đường đi ấy khi có đủ dữ liệu để trả lời tại chỗ.

Với bảng kích cỡ, mình sẽ lưu theo mẫu áo, thị trường và phiên bản bảng. Cùng nhãn M nhưng áo dáng rộng và áo ôm có thể lệch nhau vài centimet. Khi cửa hàng sửa số đo, ứng dụng chuyển sang phiên bản mới. Riêng dòng “chỉ còn 1 chiếc”, mình xem đó là thông tin để khách tham khảo. Quyết định bán chiếc cuối cùng vẫn phải do hệ thống giữ hàng xác nhận.

## 3. Kiến trúc Multi-Region hoạt động như thế nào?

Nhìn Hình 1 từ trên xuống, người triển khai quản lý ứng dụng tại vùng chính (home Region). Khi cấu hình endpoint để phục vụ nhiều vùng, Lambda sao chép mã và cấu hình của revision liên quan tới các vùng nhận bản sao. Dữ liệu đơn hàng vẫn thuộc hệ thống lưu trữ mà ứng dụng đang dùng.

![Hình 1. Định tuyến Lambda Web Functions đa vùng](../../../images/3-BlogsPosted/blog-2/01-Multi-Region.png)

*So sánh tên miền chung của MultiRegion với tên miền riêng từng vùng của PerRegion. [Amazon Web Services](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-endpoint-replication.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

Ba loại endpoint khác nhau ở cách người dùng đi đến ứng dụng.

- HomeRegion phục vụ tại vùng quản lý.
- MultiRegion dùng một tên miền chung. Route 53 ưu tiên vùng có độ trễ thấp theo khả năng định tuyến.
- PerRegion cung cấp tên miền riêng cho từng vùng để phía gọi chủ động chọn nơi gửi request.

Route 53 dựa trên số liệu độ trễ mạng thu thập theo thời gian. Với MultiRegion, việc chọn vùng này không dựa vào tình trạng hoạt động của từng Region. Ứng dụng ở Tokyo có thể vẫn nhận request dù đã mất kết nối đến hệ thống giữ hàng.

Hình 2 minh họa việc chia lưu lượng giữa các phiên bản.

![Hình 2. Chia lưu lượng theo revision](../../../images/3-BlogsPosted/blog-2/02-Revision.png)

*Production chia 90/10 giữa hai phiên bản, staging dùng một phiên bản. [Amazon Web Services](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-how-it-works.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

Ví dụ, staging có thể đưa toàn bộ request vào bản mới. Production vẫn chia 90% cho bản cũ và 10% cho bản mới. Tỉ lệ 90/10 này nói về phiên bản phần mềm. Việc chọn vùng phục vụ là một quyết định khác.

Nếu cập nhật endpoint thất bại ở một vùng, nơi đó có thể vẫn phục vụ bản cũ. Mình sẽ kiểm tra phiên bản ở từng vùng trước khi cho giao diện dùng trường dữ liệu mới.

## 4. Bài toán dữ liệu trong kiến trúc Multi-Region

Nếu backend đang kết nối thẳng đến Aurora qua địa chỉ riêng trong VPC, hãy đọc phần networking của Web Functions. AWS chỉ hỗ trợ egress network connector với HomeRegion. Một revision dùng connector này sẽ bị từ chối khi gắn với endpoint MultiRegion hoặc PerRegion.

Như vậy, với cửa hàng trên, mình sẽ giữ phần ghi đơn ở nơi có thể kết nối riêng tới database. Phần web đa vùng có thể gọi một API nghiệp vụ được xác thực để yêu cầu giữ hàng. API này cần tự kiểm tra và giữ hàng trong một thao tác an toàn, tránh để hai người cùng mua được chiếc áo cuối cùng.

Hình 3 minh họa Aurora Global Database với một cụm chính và cụm phụ ở vùng khác. Ảnh dùng cặp vùng ví dụ của AWS. Đặt bản đọc gần khách có thể giúp truy vấn danh mục, còn lệnh ghi vẫn được xử lý ở vùng chính, kể cả khi dùng chuyển tiếp ghi (write forwarding).

![Hình 3. Nơi đọc và ghi trong Aurora Global Database](../../../images/3-BlogsPosted/blog-2/03-Aurora-Global.png)

*Cụm chính nhận ghi, cụm phụ phục vụ đọc. Các vùng trong hình chỉ là ví dụ của AWS. [Amazon Web Services](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

Với DynamoDB Global Tables, nhóm có thể cân nhắc nhất quán cuối cùng đa vùng (MREC) hoặc nhất quán mạnh đa vùng (MRSC). MREC sao chép bất đồng bộ. Với MRSC, thay đổi được sao chép đồng bộ sang ít nhất một vùng khác trước khi lệnh ghi trả về thành công.

Dù lưu ở đâu, thao tác giữ chiếc áo cuối cùng phải xử lý được hai khách bấm mua gần như cùng lúc. Nếu chỉ đọc số lượng rồi trừ ở hai yêu cầu độc lập, cả hai có thể cùng nhìn thấy một chiếc còn lại.

## 5. Ví dụ phân tích độ trễ khi triển khai đa vùng

Giả sử việc đưa ứng dụng sang Tokyo giúp tiết kiệm 100 ms giữa trình duyệt và ứng dụng. Bảng kích cỡ có sẵn trong cache tại Tokyo nên khách có thể hưởng gần trọn phần thời gian đó.

Còn khi mua chiếc áo cuối cùng, ứng dụng phải kiểm tra điều kiện mua, rồi mới gửi yêu cầu giữ hàng đến hệ thống ở Mỹ. Giả sử mỗi lượt nối tiếp phát sinh thêm 80 ms.

Có thể viết gọn phần thời gian thay đổi của thao tác mua hàng như sau. Hai lượt đi về tốn thêm 2 × 80 = 160 ms. Trừ đi 100 ms tiết kiệm được ở chặng đầu, khách vẫn phải đợi thêm 60 ms.

Nếu hai bước có thể gộp vào một yêu cầu nghiệp vụ ở Mỹ, cùng giả định trên cho kết quả khác. Chỉ còn một lượt tăng 80 ms, nên tổng thời gian sẽ giảm 20 ms. Mình sẽ kiểm tra xem có gộp được hai bước đó trước khi nghĩ đến việc chuyển cả database.

## 6. Góc nhìn cá nhân về lợi ích và những đánh đổi

Đặt mình vào vị trí khách, điều mình ngại nhất là thấy nút “Thử lại” mà chẳng biết lần đầu đã đặt được chưa. Nếu Tokyo gửi yêu cầu giữ hàng rồi hết thời gian chờ, mình sẽ giữ nguyên giỏ và hiện “Chưa xác nhận được đơn. Bạn có thể kiểm tra trạng thái tại đây”. Mất phản hồi vẫn có thể xảy ra sau khi kho đã giữ áo thành công.

Để dòng thông báo đó có ích, ứng dụng cần cấp một mã cho lần đặt này trước khi gửi yêu cầu. Khách mở lại trang thì ứng dụng tra cứu bằng mã ấy. Nếu phải gửi lại, phía kho cần nhận ra mã đã xử lý và trả về kết quả cũ để tránh giữ thêm một chiếc. Đây là một ví dụ về tính idempotent của API.

Mình sẽ đo riêng thời gian xem bảng kích cỡ và thời gian chờ xác nhận mua hàng cho khách ở Nhật. Bên cạnh p95, tức mốc mà 95% lượt đo hoàn tất trong khoảng thời gian đó hoặc nhanh hơn, mình muốn thấy cả tỷ lệ hết thời gian chờ. Loại các lần thất bại khỏi báo cáo có thể khiến hệ thống trông nhanh hơn đúng lúc khách gặp khó khăn nhất.

Nếu phần chậm nhất chỉ là tải bảng kích cỡ, mình sẽ thử cache qua CDN trước. Duy trì thêm một vùng còn tốn công theo dõi lỗi, kiểm thử khi mất kết nối và tính phí truyền dữ liệu liên vùng. Mình chỉ muốn nhận thêm từng ấy việc khi chỉ ra được thao tác nào của khách sẽ nhanh hơn và nhanh hơn bao nhiêu.

## 7. Kết luận

Trước khi chọn Region thứ hai, mình sẽ vẽ đường đi của nút “Mua ngay”, đánh dấu từng chặng phải chờ và nơi có quyền giữ chiếc áo cuối cùng.

Nếu chỉ đủ thời gian tối ưu một thao tác, mọi người sẽ đo phần nào trước?

## Tài liệu tham khảo

- [AWS Lambda announces Lambda Web Functions - AWS](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-lambda-web-functions/)
- [Core concepts - AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-how-it-works.html)
- [Multi-Region deployment - AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-endpoint-replication.html)
- [Scaling behavior for Lambda Web Functions - AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-scaling.html)
- [How DynamoDB global tables work - Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html)
- [Using Amazon Aurora Global Database - Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)
- [Configuring networking for AWS Lambda Web Functions - AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-networking.html)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [Exploring AWS Lambda Web Functions for building web applications | AWS Compute Blog](https://aws.amazon.com/blogs/compute/exploring-aws-lambda-web-functions-for-building-web-applications/)
