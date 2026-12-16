---
title: "Fireside Chat with Dr. Werner Vogels"
date: 2026-10-02
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

## Thông tin sự kiện

- **Tên sự kiện:** Fireside Chat with Dr. Werner Vogels
- **Thời gian:** 09:00 ngày 02/10/2026
- **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, Thành phố Hồ Chí Minh
- **Vai trò:** Người tham dự
- **Diễn giả chính:** Dr. Werner Vogels – Vice President & Chief Technology Officer, Amazon

## Tổng quan sự kiện

Fireside Chat with Dr. Werner Vogels là một phiên giao lưu cộng đồng đặc biệt với **Dr. Werner Vogels**, CTO của Amazon và là một trong những nhân vật có ảnh hưởng lớn trong quá trình phát triển của điện toán đám mây hiện đại. Sự kiện quy tụ sinh viên, developer, software engineer, solution architect, DevOps engineer và những người quan tâm đến Cloud, AI và tương lai của ngành công nghệ.

Khác với một hội thảo kỹ thuật tập trung vào một dịch vụ cụ thể, Fireside Chat được tổ chức theo hình thức trò chuyện, chia sẻ kinh nghiệm và Q&A. Nội dung tập trung vào những bài học từ hơn hai thập kỷ xây dựng hệ thống ở quy mô rất lớn, sự phát triển của Cloud Computing, tác động của AI đối với nghề lập trình và cách người kỹ sư cần thay đổi để tiếp tục tạo ra giá trị.

Điều làm em ấn tượng là phần chia sẻ không đặt AI ở vị trí thay thế hoàn toàn developer. Ngược lại, AI làm cho khả năng viết code trở nên nhanh và dễ tiếp cận hơn, từ đó khiến những kỹ năng như **tư duy hệ thống, giao tiếp, khả năng đặt câu hỏi, đánh giá trade-off và tinh thần chịu trách nhiệm** trở nên quan trọng hơn.

## Câu chuyện về quy mô hệ thống và nguồn gốc DynamoDB

Một nội dung đáng nhớ được nhắc lại sau sự kiện là câu chuyện về quá trình Amazon phải giải quyết các giới hạn của cơ sở dữ liệu truyền thống khi lưu lượng tăng mạnh. Khi hệ thống thương mại điện tử hoạt động ở quy mô rất lớn, những giả định vốn phù hợp cho hệ thống nhỏ hơn có thể trở thành điểm nghẽn nghiêm trọng.

Từ những bài học này, Amazon phát triển tư duy về distributed systems và các hệ thống dữ liệu có khả năng mở rộng, sau này dẫn đến những công nghệ như Dynamo và Amazon DynamoDB.

Điều em học được từ câu chuyện này không chỉ nằm ở DynamoDB. Bài học lớn hơn là **kiến trúc thường được hình thành từ những vấn đề thực tế**. Một dịch vụ hay pattern không tồn tại chỉ vì nó mới hoặc hiện đại, mà vì có một giới hạn cụ thể cần được giải quyết.

Khi thiết kế hệ thống, em cần đặt câu hỏi:

- Hệ thống sẽ phản ứng thế nào khi lượng người dùng tăng đột biến?
- Thành phần nào có thể trở thành bottleneck?
- Nếu một dependency bị lỗi, toàn bộ hệ thống có dừng không?
- Dữ liệu cần consistency ở mức nào?
- Có thể chấp nhận eventual consistency trong trường hợp nào?
- Chi phí của việc tăng độ tin cậy và khả năng mở rộng là bao nhiêu?

Đây là cách tư duy thực tế hơn so với việc chỉ chọn dịch vụ theo danh sách tính năng.

## Tư duy “Renaissance Developer”

Một trong những chủ đề nổi bật nhất là khái niệm **Renaissance Developer**. Trong thời đại AI, developer có thể sử dụng các công cụ sinh code để tạo prototype nhanh hơn, nhưng khả năng tạo code nhanh không đồng nghĩa với khả năng xây dựng một hệ thống tốt.

Theo góc nhìn này, kỹ sư tương lai không nên chỉ giỏi một framework hoặc một ngôn ngữ lập trình. Công nghệ sẽ liên tục thay đổi, vì vậy những kỹ năng bền vững hơn là khả năng hiểu vấn đề, học nhanh, kết nối kiến thức giữa nhiều lĩnh vực và nhìn được toàn bộ hệ thống.

### Curiosity – Luôn tò mò và tiếp tục học

Công nghệ hiện tại có thể trở nên lỗi thời trong vài năm. Vì vậy, giá trị của một kỹ sư không thể chỉ phụ thuộc vào việc biết một công cụ cụ thể.

Em rút ra rằng việc học hiệu quả cần chuyển từ “học để nhớ công cụ” sang “học để hiểu nguyên lý”. Khi hiểu networking, distributed systems, database, security và system design, em có thể thích nghi nhanh hơn khi framework hoặc dịch vụ thay đổi.

### Systems Thinking – Tư duy hệ thống

AI có thể sinh một function hoặc một module rất nhanh, nhưng việc hiểu những module đó tương tác với nhau như thế nào vẫn cần con người.

Tư duy hệ thống đòi hỏi nhìn được:

- Luồng dữ liệu đi qua những thành phần nào.
- Dependency giữa các service.
- Failure ở một thành phần ảnh hưởng đến phần còn lại ra sao.
- Quan hệ giữa latency, reliability, consistency và cost.
- Tác động của một thay đổi nhỏ đến toàn bộ hệ thống.

Điều này rất quan trọng khi làm việc với Cloud vì một application thực tế thường là tập hợp của nhiều service thay vì một chương trình đơn lẻ.

### Communication – Giao tiếp chính xác

Một ý quan trọng khác là kỹ sư phải có khả năng giao tiếp tốt. Người dùng hoặc stakeholder có thể nói rằng họ “cần AI”, nhưng nhiệm vụ của kỹ sư là hiểu vấn đề thực sự phía sau yêu cầu đó.

Nếu hiểu sai bài toán, việc sử dụng công nghệ hiện đại hơn cũng không tạo ra sản phẩm tốt hơn. Vì vậy, giao tiếp không phải kỹ năng phụ, mà là một phần của engineering.

Em nhận ra rằng việc đặt câu hỏi rõ ràng, xác nhận requirement và giải thích trade-off cho người khác quan trọng không kém khả năng viết code.

### Ownership – “You build it, you own it”

Thông điệp về ownership là nội dung có giá trị lớn đối với em. AI có thể hỗ trợ sinh code, nhưng khi code đó được đưa vào hệ thống, trách nhiệm vẫn thuộc về người xây dựng.

Nếu code do AI tạo ra có bug, lỗ hổng bảo mật hoặc gây phát sinh chi phí, không thể xem AI là lý do để bỏ qua trách nhiệm kiểm tra.

Từ đó, em rút ra một nguyên tắc cho việc sử dụng AI coding tool:

1. Hiểu requirement trước khi yêu cầu AI viết code.
2. Review code được sinh ra.
3. Chạy test và kiểm tra hành vi thực tế.
4. Xem xét security và edge case.
5. Theo dõi hệ thống sau khi triển khai.
6. Chịu trách nhiệm với kết quả cuối cùng.

## AI và tương lai của Software Engineering

Sự kiện giúp em thay đổi cách nhìn về AI trong software engineering. AI làm giảm thời gian từ ý tưởng đến prototype và giúp thử nghiệm nhiều hướng nhanh hơn. Tuy nhiên, điều đó không làm giảm vai trò của kỹ sư; nó chuyển trọng tâm của công việc.

Khi việc viết code cơ bản trở nên nhanh hơn, giá trị của người kỹ sư chuyển sang:

- Xác định đúng vấn đề cần giải quyết.
- Thiết kế kiến trúc.
- Đưa ra tiêu chí kiểm chứng.
- Đánh giá chất lượng và rủi ro.
- Hiểu hệ thống ở mức tổng thể.
- Giao tiếp với user và stakeholder.
- Chịu trách nhiệm về sản phẩm.

Điều này giúp em hiểu rằng việc học Software Engineering trong thời đại AI không nên chỉ tập trung vào tốc độ code. Em cần đầu tư nhiều hơn vào system design, testing, security, database, networking và khả năng phân tích.

## Phần Q&A và tương tác cộng đồng

Phần hỏi đáp tạo cơ hội để người tham dự tiếp cận các góc nhìn thực tế từ một lãnh đạo công nghệ đã trải qua nhiều giai đoạn phát triển của ngành. Với em, Q&A là phần quan trọng vì những câu hỏi thường kết nối chủ đề lớn với mối quan tâm cụ thể của sinh viên và kỹ sư trẻ: nên học gì, AI thay đổi nghề nghiệp ra sao, làm thế nào để phát triển tư duy kỹ thuật và cách xây dựng sản phẩm thực sự có giá trị.

Em cũng học được rằng một câu hỏi tốt cần có ngữ cảnh rõ ràng và tập trung vào vấn đề thay vì hỏi quá rộng. Đây là kỹ năng em có thể áp dụng khi trao đổi với mentor, đồng nghiệp hoặc cộng đồng kỹ thuật.

## Trải nghiệm cá nhân

Đây là một trong những sự kiện tạo cho em nhiều cảm hứng nhất vì nội dung không chỉ xoay quanh dịch vụ AWS mà tập trung vào **cách trở thành một kỹ sư tốt hơn**.

Điều em nhớ nhất là việc công nghệ luôn thay đổi. Ngôn ngữ, framework hoặc AI tool được sử dụng hôm nay có thể không còn là lựa chọn chính trong tương lai. Những kỹ năng có giá trị lâu dài hơn là khả năng học, tư duy hệ thống, giao tiếp và ownership.

Sự kiện cũng giúp em hiểu rằng xây dựng sản phẩm không nên bắt đầu từ câu hỏi “dùng công nghệ nào”, mà nên bắt đầu từ “vấn đề nào cần giải quyết”. Đây là một thay đổi nhỏ trong cách đặt câu hỏi nhưng ảnh hưởng lớn đến cách em tiếp cận project.

## Khả năng áp dụng vào học tập và công việc

Sau sự kiện, em xác định một số điều muốn áp dụng:

- Tập trung học nguyên lý nền tảng thay vì chỉ chạy theo framework.
- Khi làm project, vẽ luồng hệ thống và dependency để rèn luyện systems thinking.
- Với code do AI hỗ trợ tạo ra, luôn review và test trước khi chấp nhận.
- Tập giải thích kiến trúc và trade-off bằng ngôn ngữ đơn giản.
- Chủ động làm sản phẩm có người dùng thật để nhận feedback và học từ vận hành thực tế.
- Duy trì thói quen đọc thêm về distributed systems và kiến trúc Cloud.

## Kết quả và giá trị đạt được

Sự kiện giúp em chuyển góc nhìn từ “developer là người viết code” sang “developer là người giải quyết vấn đề và chịu trách nhiệm cho hệ thống”. Đây là giá trị quan trọng nhất em nhận được.

Em cũng hiểu rõ hơn vì sao trong thời đại AI, kiến thức kỹ thuật nền tảng vẫn rất quan trọng. AI có thể hỗ trợ thực hiện từng phần công việc, nhưng để biết kết quả có hợp lý hay không, người kỹ sư phải có đủ hiểu biết để đánh giá.

## Những bài học chính

- Công nghệ thay đổi nhanh, nhưng curiosity, systems thinking, communication và ownership có giá trị lâu dài.
- AI giúp tạo code nhanh hơn nhưng không thay thế trách nhiệm kỹ thuật của con người.
- Kiến trúc tốt thường bắt nguồn từ việc giải quyết một vấn đề thực tế ở quy mô và điều kiện cụ thể.
- Developer cần hiểu toàn bộ hệ thống chứ không chỉ component mình đang viết.
- Sản phẩm nên bắt đầu từ nhu cầu thật của người dùng, không phải từ mong muốn sử dụng một công nghệ mới.
- “You build it, you own it” là tư duy cần duy trì kể cả khi phần lớn code được AI hỗ trợ tạo ra.

## Hình ảnh sự kiện

![Hai diễn giả trao đổi trên sân khấu trước khán giả tại văn phòng AWS](../../../images/4-EventParticipated/4.2-Event2/fireside-chat-session.jpg)

*Khoảnh khắc trong buổi trò chuyện Fireside Chat with Dr. Werner Vogels tại văn phòng AWS TP.HCM.*

![Các thành viên cộng đồng cùng chụp ảnh trước logo AWS](../../../images/4-EventParticipated/4.2-Event2/fireside-chat-group.jpg)

*Ảnh lưu niệm tập thể cùng các thành viên First Cloud AI Journey và cộng đồng AWS tại sự kiện.*

![Hai người tham dự chụp ảnh với màn hình giới thiệu Fireside Chat phía sau](../../../images/4-EventParticipated/4.2-Event2/fireside-chat-checkin.jpg)

*Em chụp ảnh lưu niệm cùng bạn tại sự kiện Fireside Chat with Dr. Werner Vogels ngày 02/10/2026.*
