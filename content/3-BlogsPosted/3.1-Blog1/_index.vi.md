---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Mỗi AI Agent tiêu tốn bao nhiêu tiền? Kiểm soát chi phí với Amazon Bedrock AgentCore và Agent Tokenomics Framework

[Xem bài đăng gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2370357313729227)

“Đơn này giao tới đâu rồi? Nếu mai chưa tới thì mình hủy được không?”

Nếu nhận được tin nhắn này, một nhân viên chăm sóc khách hàng có lẽ sẽ mở đơn hàng, xem kiện hàng đã đi đến đâu rồi tra điều kiện hủy. Với một AI agent, mỗi bước ấy có thể kéo theo một lần gọi công cụ, một lượt suy luận của mô hình, hoặc cả hai.

Mình muốn thử tính xem cửa hàng phải trả bao nhiêu để giải đáp trọn vẹn hai vế của câu hỏi. Bắt đầu từ đâu khi khách chỉ thấy vài dòng trả lời trên màn hình?

## 1. Agent Tokenomics là gì?

Trong bài này, mình dùng “agent tokenomics” để nói về cách một ứng dụng AI tiêu thụ tài nguyên và giá trị mà mỗi lần tiêu thụ mang lại. Đơn vị mình chọn để so sánh là một yêu cầu của khách được giải quyết đúng. Từ đó mình mới lần ngược lại số token, lượt gọi công cụ và thời gian xử lý.

Giả sử cửa hàng có hai agent. Một agent tra trạng thái giao hàng, agent còn lại tra chính sách hủy. Cả hai đều muốn biết kiện hàng đã bàn giao cho đơn vị vận chuyển chưa. Nếu mỗi bên tự hỏi hệ thống kho, một câu hỏi của khách đã tạo ra hai lần tra cứu cùng một thông tin.

## 2. Những yếu tố tạo nên chi phí của một AI Agent

Đầu tiên là chi phí suy luận. Với mô hình tính tiền theo token, phần đầu vào có thể gồm hướng dẫn hệ thống, lịch sử hội thoại, câu hỏi mới và dữ liệu công cụ trả về. Phần đầu ra gồm các token mô hình sinh ra. Đơn giá thay đổi theo mô hình và cách sử dụng.

Giả sử API trả về toàn bộ lịch sử mua hàng trong khi agent chỉ cần trạng thái của một kiện. Nếu ứng dụng chuyển nguyên kết quả cho mô hình ở nhiều lượt tiếp theo, dữ liệu thừa có thể bị tính vào đầu vào nhiều lần.

Ngoài phần mô hình, mình sẽ kiểm tra ba khoản sau.

- Runtime tính theo tài nguyên xử lý và bộ nhớ sử dụng theo thời gian.
- Gateway có đơn giá cho lượt gọi API thông thường và cho Search API.
- Memory có thể phát sinh phí khi ghi, lưu trữ hoặc truy xuất thông tin, tùy tính năng sử dụng.

## 3. Theo dõi chi phí với Amazon Bedrock AgentCore

Ngày 1/12/2026, AWS công bố khả năng xem chi phí ước tính trong AgentCore Observability ở dạng preview. Khi ra mắt, tính năng này có mặt tại Oregon, Bắc Virginia và Ohio.

Mình sẽ bắt đầu từ cả phiên hội thoại (session), chọn một yêu cầu cụ thể để xem chuỗi xử lý (trace), rồi xem từng thao tác (span). Nếu có hai lần gọi công cụ tra đơn, thời điểm và dữ liệu của từng lần gọi sẽ giúp giải thích vì sao chúng xuất hiện.

Hình 1 cho thấy các cách AWS hướng dẫn theo dõi chi phí theo agent. Chẳng hạn, nhóm có thể tách vai trò IAM cho từng Runtime để phân bổ chi phí hoặc dùng dữ liệu quan sát chi tiết hơn để tìm bước tốn tài nguyên.

![Hình 1. Các đường theo dõi chi phí từng agent](../../../images/3-BlogsPosted/blog-1/01-Chi-phi-AgentCore.png)

*Lần theo các nhánh từ Runtime tới công cụ phân tích để phân biệt dữ liệu sử dụng và chi phí. [Amazon Web Services](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-per-agent-cost.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

Trên dashboard mẫu ở Hình 2, mình sẽ đặt biểu đồ chi phí cạnh lượng token. Nếu chi phí tăng đúng hôm cửa hàng chạy khuyến mãi, cần kiểm tra số phiên trước khi kết luận rằng agent đang làm việc kém hiệu quả.

![Hình 2. Dashboard chi phí mẫu trên CloudWatch](../../../images/3-BlogsPosted/blog-1/02-CloudWatch.png)

*Đối chiếu xu hướng chi phí và lượng token trong ví dụ của AWS. [Amazon Web Services](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-per-agent-cost.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

AgentCore ước tính dựa trên mức sử dụng ghi nhận được và đơn giá công khai. Khi thiếu đơn giá, dấu gạch ngang có nghĩa là chưa có số ước tính. Điền số 0 vào đó sẽ làm lệch phép tính trung bình. Hóa đơn sau ưu đãi hoặc credit cũng có thể khác con số trên màn hình.

## 4. Agent Tokenomics Framework hoạt động như thế nào?

Ngày 7/12/2026, AWS giới thiệu Agent Tokenomics Framework, một dự án mã nguồn mở xây dựng trên AgentCore và Strands Agents SDK. Trong kiến trúc mẫu, nhóm vận hành đặt hạn mức và tùy chọn tối ưu ở phần quản trị. Ứng dụng đọc các thiết lập này khi xử lý yêu cầu.

Cuối mỗi lượt hội thoại, ứng dụng gửi sự kiện sử dụng qua Amazon EventBridge. Một hàm Lambda tiếp nhận và ghi số liệu vào DynamoDB. Khi bản ghi xuất hiện, lượt suy luận đó đã diễn ra.

Vì vậy, nếu cửa hàng muốn chặn một lượt gọi quá tốn kém, ứng dụng cần kiểm tra hạn mức trước khi gọi. Bật màn hình theo dõi chi phí trong AgentCore chưa tự thiết lập các quy tắc của dự án mẫu.

## 5. Ví dụ minh họa cách tính chi phí

Mình thử tính riêng hai khoản của AgentCore Gateway theo bảng giá AWS. Giả sử mỗi tháng có 10.000 phiên, mỗi phiên gọi 4 API thông thường và 1 Search API.

- 40.000 lượt API thông thường × 0,005 USD/1.000 lượt = 0,20 USD.
- 10.000 lượt Search API × 0,025 USD/1.000 lượt = 0,25 USD.

Tổng cộng 0,45 USD cho hai khoản này. Chi phí model, Runtime, Memory và các dịch vụ phía sau vẫn phải tính riêng.

Nếu mỗi phiên bớt được một lần gọi API thông thường thì riêng phí Gateway chỉ giảm 0,05 USD/tháng. Điều đáng tìm hiểu tiếp là lượt gọi ấy có trả về cả lịch sử mua hàng rồi đẩy hàng nghìn token vào lần suy luận tiếp theo hay không.

Mình thử đổi cách tính với một bộ 100 câu hỏi giả định. Phiên bản A tiêu hết 10 USD và xử lý đúng 90 câu. Phiên bản B rút gọn ngữ cảnh, tiêu hết 8 USD nhưng chỉ xử lý đúng 65 câu.

- A mất 10 ÷ 90 ≈ 0,111 USD cho một câu đúng.
- B mất 8 ÷ 65 ≈ 0,123 USD cho một câu đúng.

Ở đây, tổng chi phí giảm 20% nhưng chi phí cho mỗi kết quả đúng lại tăng khoảng 11%. Phép so sánh này dùng tổng chi phí giả định của từng phiên bản, độc lập với ví dụ Gateway ở trên.

## 6. Góc nhìn cá nhân về việc tối ưu chi phí AI Agent

Mình sẽ nhìn hai mốc thời gian trong nhật ký trước khi bỏ một lượt tra cứu. Nếu hai agent hỏi cách nhau vài mili giây trong cùng một lần trả lời, mình nghiêng về dùng chung kết quả. Còn nếu khách quay lại sau bữa trưa và bấm hủy thật, mình muốn hệ thống kiểm tra lại ngay lúc xử lý. Trong khoảng đó, shipper có thể đã nhận hàng.

Thử nối thêm một câu của khách vào đoạn chat đầu bài. “Thế còn đơn hôm qua?” Đến đây mình muốn giữ lại ý định hỏi về điều kiện hủy và thông tin vừa đủ để phân biệt hai đơn. Mình sẽ bỏ phần mô tả sản phẩm dài cả trang. Nếu chỉ giữ mã đơn gần nhất, bot rất dễ trả lời trôi chảy về nhầm kiện hàng.

Nếu bot báo đúng “đơn đang giao” rồi hứa “mai bạn cứ bấm hủy” dù cửa hàng đã ngừng nhận hủy, mình sẽ chấm phần tra cứu đạt, phần tư vấn trượt. Khi so hai phiên bản, mình vẫn tính cả yêu cầu này là chưa giải quyết được. Khách có thể dựa vào lời hứa đó để quyết định có đặt một đơn khác hay không.

Ngược lại, nếu khách có hai đơn mà bot hỏi thêm “Bạn đang nói đến đơn áo hay đơn giày?”, mình sẵn sàng trả thêm cho lượt hội thoại ấy. Khi đọc báo cáo, mình muốn xem bao nhiêu lần bot hỏi để làm rõ và bao nhiêu lần khách phải nhắc lại thông tin đã cung cấp. Cả hai đều làm tăng số lượt chat nhưng chỉ một trong hai khiến mình muốn sửa prompt ngay.

## 7. Kết luận

Với cửa hàng này, thay đổi đầu tiên mình muốn thử là giới hạn dữ liệu mà công cụ tra đơn trả về. Sau đó mình sẽ chạy lại cùng bộ câu hỏi, đặc biệt là những cuộc trò chuyện có hai đơn hàng hoặc có thay đổi trạng thái giữa chừng.

Nếu đang làm chatbot hỗ trợ khách hàng, mọi người sẽ tính một phiên thành công ngay khi bot trả lời đúng, hay chờ xem khách có phải liên hệ lại vì cùng vấn đề không?

## Tài liệu tham khảo

- [Amazon Bedrock AgentCore adds cost visibility for every agent and fleet, plus lower-cost evaluations - AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/)
- [How cost estimates are calculated - Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/acv-how-agent-cost-is-calculated.html)
- [Observability, audit logging, and tracing for your agents - Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
- [Add memory to your Amazon Bedrock AgentCore agent - Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
- [Monitor per-agent costs with Amazon CloudWatch - Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-per-agent-cost.html)
- [Introducing Agent Tokenomics Framework: govern and optimize agentic AI costs on Amazon Bedrock AgentCore | AWS Open Source Blog](https://aws.amazon.com/blogs/opensource/introducing-agent-tokenomics-framework-govern-and-optimize-agentic-ai-costs-on-amazon-bedrock-agentcore/)
- [Amazon Bedrock AgentCore Pricing - AWS](https://aws.amazon.com/bedrock/agentcore/pricing/)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
