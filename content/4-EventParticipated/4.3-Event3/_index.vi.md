---
title: "AWS for Software & Financial Services Companies Day"
date: 2026-10-08
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## Thông tin sự kiện

- **Tên sự kiện:** AWS for Software & Financial Services Companies Day
- **Thời gian:** 09:00 ngày 08/10/2026
- **Địa điểm:** Khách sạn Sheraton Saigon Grand Opera
- **Vai trò:** Người tham dự
- **Đơn vị tổ chức:** Amazon Web Services (AWS)
- **Hình thức:** Technical sessions, customer sharing, hands-on workshops và networking

## Tổng quan sự kiện

AWS for Software & Financial Services Companies Day là chương trình dành cho các đội ngũ phát triển phần mềm và dịch vụ tài chính, tập trung vào câu hỏi: **làm thế nào đưa AI từ một bản demo ấn tượng trở thành hệ thống có thể vận hành an toàn và ổn định trong production**.

Điểm khác biệt của sự kiện là nội dung không chỉ nói về model hoặc prompt. Các phiên chia sẻ kết nối nhiều lớp của một hệ thống AI hoàn chỉnh: application, data, security, observability, migration, modernization và cách tổ chức quy trình phát triển. Buổi chiều có các workshop thực hành với **Kiro** và **Amazon Bedrock AgentCore**, giúp người tham dự nhìn thấy cách những khái niệm ở phần trình bày được chuyển thành quy trình xây dựng thực tế.

Sự kiện giúp em hiểu rõ hơn rằng khi AI được đưa vào sản phẩm doanh nghiệp, tiêu chí thành công không phải chỉ là “AI trả lời được”, mà là hệ thống phải **đáng tin cậy, có thể quan sát, kiểm soát được chi phí, bảo vệ dữ liệu và có cơ chế đánh giá chất lượng**.

## Khai mạc – Từ AI Demo đến hệ thống Production

Phần mở đầu đặt ra một câu hỏi rất thực tế: **Điều gì phân biệt một AI demo với một hệ thống có thể vận hành lâu dài?**

Một prototype có thể hoạt động tốt trong một buổi demo, nhưng khi có người dùng thật, dữ liệu thật và yêu cầu bảo mật thật, hệ thống phải giải quyết nhiều vấn đề khác:

- Model có tạo kết quả ổn định không?
- Hệ thống có chịu được lượng request tăng cao không?
- Có theo dõi được latency, lỗi và chi phí không?
- Dữ liệu nào được phép đưa vào model?
- Agent có thể thực hiện những hành động nào?
- Nếu Agent đưa ra quyết định sai thì có thể phát hiện và phục hồi không?

Cách đặt vấn đề này giúp em thay đổi cách nhìn về AI application. Thay vì chỉ hỏi “model nào tốt nhất”, cần nhìn cả hệ thống xung quanh model.

## Session 1 – From Prototype to Production: Solving Agentic AI's Toughest Challenges

Phiên này tập trung vào các vấn đề khó nhất khi đưa AI Agent vào production.

### Operational Excellence

Một hệ thống production cần có khả năng quan sát và vận hành. Với AI Agent, điều này bao gồm không chỉ CPU hoặc memory mà còn các metric như latency của model, số lần gọi tool, token usage, tỷ lệ lỗi và chi phí.

Em nhận ra observability cho AI cần trả lời được câu hỏi: **Agent đã suy luận và hành động theo chuỗi nào trước khi tạo ra kết quả?** Nếu chỉ nhìn output cuối cùng, việc debug có thể rất khó.

### Data and Context

AI Agent phụ thuộc rất nhiều vào context. Model mạnh nhưng được cung cấp dữ liệu sai, thiếu hoặc cũ vẫn có thể đưa ra kết luận sai.

Các khái niệm như retrieval, RAG, short-term memory và long-term memory giúp em hiểu rõ hơn cách một Agent duy trì ngữ cảnh qua nhiều bước tương tác. Điều quan trọng không phải đưa càng nhiều dữ liệu càng tốt, mà là cung cấp **đúng dữ liệu, đúng thời điểm và đúng quyền truy cập**.

### Reliability và Evaluation

Một bài học quan trọng là không nên dùng AI cho mọi loại logic. Những phần cần kết quả xác định như validation, phép tính, business rule hoặc kiểm tra điều kiện nên được thực hiện bằng code truyền thống khi phù hợp.

AI nên được dùng cho phần thật sự cần reasoning hoặc xử lý thông tin không cấu trúc. Cách kết hợp **deterministic code + AI Agent** giúp hệ thống dễ kiểm thử hơn, giảm chi phí và tăng tính dự đoán.

Bên cạnh đó, evaluation phải trở thành một phần của lifecycle thay vì chỉ kiểm tra thủ công một vài prompt.

### Trust, Security và Guardrails

AI Agent có thể gọi tool và API, vì vậy security trở thành yếu tố bắt buộc. Agent cần identity, quyền hạn giới hạn và boundary rõ ràng.

Từ phần này, em hiểu rằng “Agent có thể làm được” khác với “Agent được phép làm”. Một hệ thống an toàn phải có policy kiểm soát hành động và có guardrail trước các thao tác nhạy cảm.

## Session 2 – Building High-Quality Data Products for AI Agents

Phiên thứ hai tập trung vào dữ liệu – yếu tố quyết định chất lượng của AI Agent.

Một data product phục vụ AI cần nhiều hơn việc có schema và dữ liệu được lưu trong database. Dữ liệu phải:

- **Trusted:** có chất lượng và được kiểm chứng.
- **Contextual:** có đủ ý nghĩa nghiệp vụ.
- **Traceable:** có thể truy vết nguồn gốc.
- **Governed:** có ownership và quyền truy cập rõ ràng.
- **Operational:** đủ mới và sẵn sàng cho hệ thống sử dụng.

### Data Contract

Khái niệm data contract giúp em hiểu rằng giữa producer và consumer của dữ liệu cần có thỏa thuận rõ ràng về schema, chất lượng, freshness, versioning và quyền truy cập.

Nếu Agent dựa vào một field nhưng ý nghĩa của field thay đổi mà không có quản lý version, hệ thống có thể vẫn chạy nhưng đưa ra quyết định sai.

### Metadata và Semantic Context

Technical metadata cho biết bảng có những column nào, nhưng chưa chắc giải thích được ý nghĩa nghiệp vụ. Agent cần thêm business glossary, semantic layer và các quan hệ giữa entity để hiểu dữ liệu gần với cách con người hiểu.

Đây là điểm em thấy rất quan trọng: vấn đề của AI không phải lúc nào cũng là thiếu dữ liệu, mà nhiều khi là thiếu **ngữ cảnh để hiểu dữ liệu**.

### Governance và Authorization

Dữ liệu tốt vẫn không thể được cấp toàn bộ cho Agent. Hệ thống cần kiểm soát access ở nhiều lớp: identity của Agent, service role, quyền được ủy quyền từ người dùng và policy trước khi gọi tool.

Điều này cho em góc nhìn rõ hơn về security trong AI: authorization phải được thiết kế ngay từ kiến trúc, không phải thêm vào sau khi prototype hoàn thành.

## Session 3 – Migration at Scale with Agentic AI: AWS Transform and Beyond

Phiên này trình bày cách AI có thể hỗ trợ cloud migration và modernization ở quy mô lớn.

Thay vì xem migration là một chuỗi thao tác thủ công, có thể sử dụng AI để hỗ trợ discovery, phân tích dependency, lập kế hoạch, sinh transformation và phối hợp giữa nhiều bước.

Ba mức độ tiếp cận có thể được hình dung:

- **Assist:** AI hỗ trợ con người trong quy trình đã có.
- **Automate:** AI tự động hóa nhiều bước nhưng vẫn có approval gate.
- **Orchestrate:** Agent phối hợp nhiều tool và workflow để xử lý một workstream lớn.

Điều em học được là mức độ tự động hóa phù hợp phụ thuộc vào rủi ro và yêu cầu kiểm soát. Với các thao tác có tác động lớn, human approval vẫn rất cần thiết.

AWS Transform và Kiro được nhắc đến như những công cụ có thể hỗ trợ quá trình modernization và tương tác với workflow bằng ngôn ngữ tự nhiên.

## Buổi chiều – Hands-on Workshops

Chương trình có hai workshop song song.

### Track A – Build with Kiro: From Spec to Working Application

Track này giới thiệu cách phát triển ứng dụng theo hướng **spec-driven development**. Thay vì bắt đầu bằng việc yêu cầu AI “viết một ứng dụng”, quy trình được tổ chức theo từng bước:

1. Làm rõ requirement.
2. Chuyển requirement thành specification có cấu trúc.
3. Lập kế hoạch triển khai.
4. Sinh code theo từng task.
5. Review và kiểm chứng kết quả.

Em đặc biệt quan tâm tới cách tiếp cận này vì nó giảm việc prompt ngẫu nhiên và giúp AI làm việc trong phạm vi rõ ràng hơn.

### Track B – Build & Deploy AI Agents on Amazon Bedrock AgentCore using Vibe Coding with Kiro

Track thứ hai tập trung vào lifecycle của AI Agent từ phát triển đến triển khai trên Cloud.

Amazon Bedrock AgentCore cung cấp các thành phần giúp chạy, quản lý và mở rộng Agent. Từ góc nhìn người học, phần quan trọng là hiểu rằng đưa Agent lên production cần runtime, memory, identity, observability và security chứ không đơn giản là chạy một script chứa prompt.

Kiro đóng vai trò hỗ trợ quá trình phát triển, trong khi AgentCore hướng tới lớp vận hành Agent.

## Customer Spotlight – Kiểm soát AI khi tác động lên hạ tầng

Phần chia sẻ từ Kyanon Digital về remediation trong Kubernetes cho thấy rủi ro khi để LLM tự động thay đổi hạ tầng.

Một mô hình AI có thể đề xuất thay đổi nhanh, nhưng nếu không có validation và giới hạn phạm vi, một thay đổi sai có thể làm ảnh hưởng nhiều workload cùng lúc.

Bài học em ghi nhận là mọi workflow AI có quyền thực thi cần:

- Xác định blast radius.
- Có bước kiểm tra trước khi apply.
- Giới hạn quyền của Agent.
- Có logging và evidence.
- Có rollback hoặc cơ chế phục hồi.
- Duy trì human approval cho hành động rủi ro cao.

## Học hỏi từ cách các diễn giả trình bày

Ngoài nội dung kỹ thuật, em cũng học được cách các diễn giả xây dựng một bài trình bày dễ theo dõi.

Thay vì bắt đầu bằng danh sách dịch vụ AWS, họ thường bắt đầu từ một vấn đề thực tế, sau đó giải thích vì sao cách hiện tại chưa đủ và cuối cùng mới đưa ra architecture pattern hoặc dịch vụ phù hợp.

Cách trình bày này giúp em rút ra một số nguyên tắc cho việc báo cáo kỹ thuật:

- Bắt đầu từ vấn đề.
- Giải thích rủi ro nếu vấn đề không được xử lý.
- Đưa ra lựa chọn và trade-off.
- Dùng architecture để minh họa trách nhiệm của từng thành phần.
- Kết thúc bằng bài học có thể áp dụng.

## Trải nghiệm cá nhân

Đây là sự kiện giúp em có góc nhìn đầy đủ nhất về việc đưa AI vào production. Trước đó, nhiều nội dung em học thường tập trung vào việc gọi model hoặc tạo chatbot. Sau sự kiện, em nhận ra một AI system thực tế phải giải quyết cả data engineering, security, operations và governance.

Điều em thấy hữu ích nhất là sự liên kết giữa các session: session đầu nói về yêu cầu của Agent production, session thứ hai giải thích nền tảng dữ liệu mà Agent cần, session thứ ba mở rộng sang migration và automation ở quy mô lớn. Buổi chiều tiếp tục chuyển các ý tưởng đó thành quy trình build và deploy.

## Khả năng áp dụng vào học tập và dự án

Sau sự kiện, em muốn áp dụng một số nguyên tắc:

- Tách deterministic logic khỏi reasoning của AI.
- Bổ sung logging và evaluation khi xây AI feature.
- Kiểm soát quyền của Agent theo least privilege.
- Xác định nguồn dữ liệu và freshness trước khi dùng RAG.
- Viết requirement/spec rõ ràng trước khi dùng AI coding agent.
- Không xem deploy là bước cuối; cần theo dõi, đánh giá và cải tiến sau deploy.

## Kết quả và giá trị đạt được

Sự kiện giúp em hiểu sâu hơn về **production engineering cho AI**. em không còn nhìn AI Agent chỉ là model + prompt mà là một hệ thống gồm model, memory, data, tool, policy, monitoring và workflow.

Đây là kiến thức có giá trị trực tiếp cho định hướng Cloud và AI của em vì nó giúp kết nối các chủ đề vốn học riêng lẻ như AWS, software engineering, security và AI thành một kiến trúc thống nhất.

## Những bài học chính

- Production AI cần observability, security, reliability, evaluation và cost control.
- Dữ liệu cho AI phải trusted, contextual, traceable và governed.
- Deterministic code vẫn rất quan trọng; không nên dùng AI cho mọi logic.
- Agent cần identity và quyền hạn rõ ràng trước khi được phép gọi tool.
- Migration và modernization có thể được hỗ trợ bởi AI nhưng human approval vẫn cần thiết.
- Spec-driven development giúp làm việc với AI coding tool có cấu trúc hơn.
- Khi AI được phép tác động lên hạ tầng, blast radius và rollback phải được xem xét từ đầu.

## Hình ảnh sự kiện

![Bốn người tham dự chụp ảnh trước phông nền sự kiện AWS](../../../images/4-EventParticipated/4.3-Event3/aws-financial-services-checkin.jpg)

*Em chụp ảnh lưu niệm cùng các bạn tại sự kiện AWS for Software & Financial Services Companies Day ngày 08/10/2026.*

![Hội trường với hai màn hình trình chiếu tên sự kiện và các dãy bàn dành cho khách tham dự](../../../images/4-EventParticipated/4.3-Event3/aws-financial-services-conference.jpg)

*Không gian hội nghị tại khách sạn Sheraton Saigon Grand Opera, TP.HCM.*

![Slide giới thiệu Workshop B về Kiro và Amazon Bedrock AgentCore ở cấp độ trung cấp và nâng cao](../../../images/4-EventParticipated/4.3-Event3/workshop-b-introduction.jpg)

*Em tham gia Workshop B với chủ đề “Build & Deploy AI Agents on Amazon Bedrock AgentCore using Vibe Coding with Kiro”, tập trung vào xây dựng và triển khai AI Agent trên nền tảng AWS.*

![Diễn giả đứng cạnh màn hình hướng dẫn truy cập Workshop B bằng mã QR](../../../images/4-EventParticipated/4.3-Event3/workshop-b-access.jpg)

*Diễn giả hướng dẫn người tham dự truy cập môi trường thực hành để bắt đầu Workshop B với Kiro và Amazon Bedrock AgentCore.*
