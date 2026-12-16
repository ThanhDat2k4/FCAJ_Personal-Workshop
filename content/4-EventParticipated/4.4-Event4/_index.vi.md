---
title: "FCAJ Community Day"
date: 2026-10-31
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

## Thông tin sự kiện

- **Tên sự kiện:** FCAJ Community Day
- **Thời gian:** 09:00 ngày 31/10/2026
- **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, Thành phố Hồ Chí Minh
- **Vai trò:** Người tham dự
- **Đơn vị tổ chức:** Cộng đồng First Cloud AI Journey (FCAJ) /

 AWS Study Group
- **Hình thức:** Chuỗi phiên chia sẻ kỹ thuật và kinh nghiệm thực tế từ kỹ sư doanh nghiệp và thực tập sinh

## Tổng quan sự kiện

FCAJ Community Day là buổi sinh hoạt cộng đồng nơi các kỹ sư đang làm việc trong ngành và các bạn tham gia chương trình First Cloud AI Journey chia sẻ những bài học thực tế trong quá trình học và triển khai công nghệ.

Điểm em đánh giá cao ở sự kiện là nội dung không chỉ tập trung vào một dịch vụ AWS. Các session đi từ **lộ trình học AWS cho người mới**, cách xây dựng **Software Factory với AI**, kiến trúc **serverless real-time**, **AWS Lambda Web Adapter**, xử lý bất đồng bộ với **Amazon SQS**, đến kinh nghiệm **đóng góp open source**.

Nhờ đó, sự kiện tạo thành một bức tranh khá đầy đủ về hành trình của một người học Cloud: bắt đầu từ kiến thức nền tảng, xây project, gặp lỗi thực tế, cải thiện kiến trúc và từng bước tham gia vào cộng đồng kỹ thuật.

## Session 1 – AWS Roadmap for Beginners

Session đầu tiên tập trung vào cách người mới có thể tiếp cận AWS theo lộ trình có cấu trúc thay vì học từng dịch vụ rời rạc.

Các tài nguyên được nhắc đến gồm AWS Study Group, AWS Skill Builder, AWS Builder Center và AWS Cloud Quest. Mỗi nền tảng phục vụ một mục tiêu khác nhau: hands-on lab, học theo role, đọc và chia sẻ bài viết kỹ thuật, hoặc học theo hình thức gamification.

Điều em ghi nhớ nhất là quy trình làm lab an toàn:

1. Hiểu dịch vụ trước khi tạo resource.
2. Thực hành với phạm vi nhỏ.
3. Kiểm tra lỗi và metric.
4. **Clean up resource sau khi hoàn thành.**

Bước clean up nghe có vẻ đơn giản nhưng rất quan trọng với AWS vì tài nguyên bị quên có thể tiếp tục phát sinh chi phí. Từ đó, em hiểu rằng cost awareness phải trở thành thói quen ngay từ giai đoạn học, không đợi đến khi làm hệ thống production.

## Session 2 – Lessons Learned from Building Software Factories with AI

Phiên chia sẻ từ CloudThinker mang đến góc nhìn thực tế về việc một đội kỹ thuật áp dụng AI vào toàn bộ software development lifecycle.

Một số ý nổi bật:

- AI coding agent có thể tạo ra lượng thay đổi rất lớn, khiến **human review** trở thành bottleneck mới.
- Nhóm dành nhiều thời gian cho việc thảo luận và làm rõ vấn đề trước khi code.
- AI được yêu cầu tạo diagram, dashboard hoặc artifact để con người review.
- Các thay đổi cần được kiểm chứng bằng test, screenshot hoặc evidence thay vì chỉ tin vào câu trả lời của Agent.
- CI/CD và môi trường development cũng cần tối ưu để theo kịp tốc độ tạo code của AI.

Điều này giúp em hiểu rằng tăng tốc độ viết code không tự động tăng tốc độ phát triển sản phẩm. Nếu requirement không rõ, test yếu hoặc review không theo kịp, AI chỉ giúp tạo lỗi nhanh hơn.

Bài học quan trọng đối với em là **evidence over confidence**: một Agent nói rằng “đã sửa xong” chưa đủ; cần test, log hoặc bằng chứng để xác nhận.

## Session 3 – Hành trình xây dựng Real-time Serverless Web Game

Một thực tập sinh FCAJ chia sẻ quá trình xây dựng web game multiplayer real-time bằng các dịch vụ serverless như:

- AWS Lambda
- Amazon DynamoDB
- Amazon SQS
- Amazon EventBridge
- Amazon API Gateway
- Amazon Cognito
- AWS Amplify
- AWS CDK

Điểm giá trị của session không phải chỉ là danh sách service mà là những lỗi đã gặp trong quá trình triển khai.

### Bài học từ việc dùng sai dịch vụ

Một ví dụ đáng nhớ là việc sử dụng SQS cho cơ chế timer khiến hệ thống tạo ra số lượng request rất lớn dù không có nhiều hoạt động thực tế. Sau đó kiến trúc được điều chỉnh để dùng EventBridge phù hợp hơn cho bài toán theo dõi thời gian.

Từ ví dụ này em hiểu rằng một dịch vụ có thể hoạt động về mặt kỹ thuật nhưng vẫn là lựa chọn kiến trúc không phù hợp. Khi chọn service cần hiểu rõ access pattern và cách tính phí.

### Least Privilege và Secret Management

Session cũng nhấn mạnh không nên gom mọi permission vào một IAM role duy nhất. Mỗi component chỉ nên có quyền đúng với tác vụ cần thực hiện.

Tương tự, secret không nên được lưu trực tiếp trong code hoặc cấu hình thiếu bảo vệ. AWS Systems Manager Parameter Store hoặc AWS Secrets Manager giúp quản lý secret tốt hơn.

### Infrastructure as Code

Việc chuyển từ cấu hình thủ công trên Console sang AWS CDK/CloudFormation giúp kiến trúc có thể tái tạo, review và version control.

Đây là một thay đổi quan trọng từ “làm lab” sang “làm engineering”.

## Session 4 – Re-architecting Web Applications with AWS Lambda Web Adapter

Session này giới thiệu một cách tiếp cận khác khi chạy web application trên AWS Lambda.

Thay vì tách mỗi route thành một Lambda function, có thể đóng gói toàn bộ web application như Express, FastAPI hoặc framework khác thành container và sử dụng **Lambda Web Adapter**.

Cách tiếp cận này giúp em hiểu serverless không phải lúc nào cũng đồng nghĩa với “mỗi function là một endpoint”. Kiến trúc cần dựa vào workload.

Một số tiêu chí cần cân nhắc:

- Cold start.
- Số lượng request đồng thời.
- Latency.
- Cost.
- Dependency của application.
- Cách routing traffic.
- Mức độ phù hợp với container.

Session giúp em nhìn rõ hơn trade-off giữa kiến trúc Lambda truyền thống và việc chạy cả web app trên Lambda.

## Session 5 – Asynchronous Processing with Amazon SQS

Session về SQS giải thích cách xử lý các tác vụ mất nhiều thời gian mà không khiến người dùng phải chờ request đồng bộ.

Một luồng điển hình:

1. Client gửi request tạo job.
2. API trả về trạng thái `Pending`.
3. Job được gửi vào SQS.
4. Worker nhận message và xử lý.
5. Trạng thái được cập nhật sau khi hoàn thành.

### Visibility Timeout

Khi một consumer nhận message, message được ẩn trong khoảng visibility timeout. Nếu xử lý lâu hơn timeout mà không gia hạn, message có thể được nhận lại và xử lý trùng.

Điều này giúp em hiểu vì sao consumer cần thiết kế **idempotent**.

### Long Polling

Thay vì liên tục hỏi queue có message hay không, long polling giúp giảm request không cần thiết và tối ưu chi phí.

### Dead-Letter Queue

DLQ giữ các message thất bại sau nhiều lần retry để đội vận hành có thể kiểm tra sau, tránh một message lỗi làm nghẽn luồng chính.

Đây là những khái niệm rất thực tế và có thể áp dụng ngay vào các hệ thống event-driven.

## Session 6 – Open Source Contribution với AWS CDK

Phiên cuối chia sẻ về hành trình đóng góp cho các dự án open source lớn như AWS CDK, Terraform hoặc Kubernetes.

Bài học em nhận được là không cần bắt đầu bằng một feature lớn. Contributor mới có thể:

- Tìm issue có nhãn `good first issue`.
- Bắt đầu từ update nhỏ hoặc refactor đơn giản.
- Đọc contribution guide.
- Giữ pull request nhỏ.
- Kiên nhẫn với quá trình review.
- Duy trì thói quen đóng góp đều đặn.

Điều này giúp em thay đổi suy nghĩ rằng phải rất giỏi mới có thể đóng góp open source. Thực tế, việc tham gia giải quyết những issue nhỏ cũng là một cách học codebase và quy trình engineering rất hiệu quả.

## Học hỏi từ những lỗi thực tế

Điểm đặc biệt của Community Day là nhiều diễn giả không chỉ trình bày “kiến trúc đúng”, mà còn chia sẻ **kiến trúc đã sai như thế nào và họ sửa ra sao**.

Đây là phần em thấy có giá trị vì tài liệu thường mô tả best practice, trong khi kinh nghiệm thực tế giúp hiểu vì sao best practice tồn tại.

Một số bài học em ghi lại:

- Dùng sai service có thể gây chi phí ngay cả khi hệ thống ít người dùng.
- IAM permission rộng giúp phát triển nhanh lúc đầu nhưng tạo rủi ro lâu dài.
- Secret management cần thiết kế ngay từ đầu.
- AI output cần evidence.
- Queue consumer cần xử lý duplicate.
- Infrastructure nên được version control.
- Monitoring và budget alert nên có từ giai đoạn project nhỏ.

## Trải nghiệm cá nhân

Community Day tạo cảm giác gần gũi hơn các hội thảo lớn vì nhiều nội dung đến từ những người đang trực tiếp học và xây project giống với giai đoạn của em.

Việc nghe một thực tập sinh kể về lỗi cost hoặc kiến trúc sai giúp em dễ liên hệ hơn so với chỉ đọc tài liệu. em nhận ra lỗi là một phần bình thường của quá trình học, nhưng điều quan trọng là biết quan sát metric, tìm nguyên nhân và biến sự cố thành bài học.

Em cũng học được cách trình bày kỹ thuật tốt: đưa ra tình huống thực tế, mô tả kiến trúc ban đầu, chỉ ra vấn đề, giải thích thay đổi và kết thúc bằng bài học.

## Khả năng áp dụng vào học tập và dự án

Sau sự kiện, em muốn duy trì các thói quen sau:

- Luôn xóa tài nguyên không còn sử dụng sau khi làm lab.
- Thiết lập AWS Budget hoặc cảnh báo chi phí cho project.
- Áp dụng least privilege cho IAM.
- Dùng Parameter Store/Secrets Manager thay vì hard-code secret.
- Thiết kế SQS consumer idempotent và có DLQ.
- Sử dụng IaC cho hạ tầng có nhiều resource.
- Khi dùng AI coding tool, yêu cầu test hoặc evidence thay vì chỉ đọc kết luận.
- Tìm một `good first issue` để bắt đầu làm quen với open source.

## Kết quả và giá trị đạt được

Sự kiện giúp em củng cố kiến thức Cloud theo góc nhìn vận hành thực tế. Em không chỉ học “cách tạo một dịch vụ AWS” mà hiểu thêm **khi nào nên dùng, dùng sai sẽ gây hậu quả gì và cần kiểm soát rủi ro ra sao**.

Ngoài ra, các session về AI Software Factory và open source giúp em mở rộng góc nhìn về quy trình phát triển phần mềm hiện đại. Coding chỉ là một phần; review, test, CI/CD, documentation và cộng đồng cũng có vai trò rất lớn.

## Những bài học chính

- Clean up resource và theo dõi chi phí phải trở thành thói quen.
- AI tăng tốc phát triển nhưng output phải được xác minh bằng evidence.
- Chọn dịch vụ AWS dựa trên workload, không chỉ dựa trên việc dịch vụ “có thể làm được”.
- Serverless architecture vẫn cần hiểu concurrency, retry, timeout và cost.
- SQS cần visibility timeout phù hợp, DLQ và idempotent consumer.
- IAM nên tuân theo least privilege và secret cần được quản lý an toàn.
- IaC giúp hạ tầng có thể review, version và tái tạo.
- Open source có thể bắt đầu từ những contribution nhỏ nhưng đều đặn.

## Hình ảnh sự kiện

![Ba người tham dự chụp ảnh cùng nhau trong phòng hội thảo tại FCAJ Community Day](../../../images/4-EventParticipated/4.4-Event4/fcaj-community-day-checkin.jpg)

*Em chụp ảnh lưu niệm cùng các bạn tại sự kiện FCAJ Community Day, tổ chức tại văn phòng AWS TP.HCM ngày 31/10/2026.*

![Diễn giả đứng cạnh màn hình giới thiệu phiên AWS Lambda Web Functions](../../../images/4-EventParticipated/4.4-Event4/fcaj-community-day-lambda-web-functions.jpg)

*Phiên chia sẻ “AWS Lambda Web Functions – Rethinking Serverless Web Architecture” của diễn giả Thinh Nguyen, với chủ đề về cách tiếp cận kiến trúc ứng dụng web theo mô hình serverless trên AWS.*
