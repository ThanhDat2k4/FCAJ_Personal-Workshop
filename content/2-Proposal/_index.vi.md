---
title: "Đề xuất dự án "
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# FinMate AI
## Ứng dụng quản lý thu chi cá nhân cho sinh viên trên AWS

### 1. Tổng quan

Buổi sáng em mua đồ ăn hết 12.000 đồng rồi gửi xe 8.000 đồng. Đến cuối ngày, em vẫn nhớ đã tiêu 20.000 đồng nhưng nếu chỉ ghi một dòng thì tiền gửi xe dễ bị tính vào tiền ăn. Từ tình huống này, em đặt ra một yêu cầu cho FinMate AI. Người dùng có thể kể lại nhiều khoản chi trong một câu và vẫn xem được từng khoản riêng biệt khi tổng kết tháng.

Em đề xuất một ứng dụng web cho phép sinh viên ghi thu chi thủ công hoặc nhập khoản chi bằng chữ, ảnh hóa đơn và giọng nói. AI chuẩn bị bản nháp để người dùng kiểm tra. Sổ giao dịch đã lưu là cơ sở tính ngân sách và báo cáo. Cách chia việc này giúp người dùng tìm được nguyên nhân khi tổng chi khác với số tiền họ nhớ.

[Thử FinMate AI](https://production.d2bw882qh0vi8h.amplifyapp.com/) · [Xem Workshop](../5-workshop/)

### 2. Mục tiêu và phạm vi

Mục tiêu của phiên bản đầu là giúp một sinh viên trả lời ba câu hỏi. Tháng này mình nhận được bao nhiêu, đã chi vào đâu và còn bao nhiêu trong ngân sách? Em dùng các tình huống sau để đánh giá từng chức năng.

| Nhóm | Phạm vi phiên bản đầu | Tiêu chí nghiệm thu |
|---|---|---|
| Tài khoản | Đăng nhập, cấu hình cá nhân và xóa tài khoản | API bảo vệ trả 401 khi thiếu token. Tài khoản B không đọc được giao dịch của A. |
| Sổ thu chi | Thêm, xóa khoản thu, quản lý khoản chi và danh mục | Với sổ trống, thu 120.000 đồng và chi 20.000 đồng cho chênh lệch 100.000 đồng. |
| Nhập nhanh | Tạo, sửa, hủy và xác nhận bản nháp chi tiêu | Hủy giữ nguyên tổng chi. Xác nhận hai lần cùng một bản nháp chỉ ghi sổ một lần. |
| Theo dõi | Ngân sách tháng, xu hướng tuần, xuất dữ liệu, thông báo và nhắc theo tùy chọn | Đối chiếu tổng với sổ và kiểm tra cảnh báo ở mức 80% và 100% ngân sách. |

**Giới hạn phạm vi.** Người dùng tự ghi khoản thu và tự đặt ngân sách. Đồng bộ tài khoản ngân hàng, chuyển tiền, đầu tư và tư vấn tài chính chuyên sâu nằm ngoài phạm vi workshop. Em đánh giá tính đúng của sổ và khả năng kiểm tra lại dữ liệu. Muốn đo mức tiết kiệm thời gian cần có thêm thử nghiệm với sinh viên.

### 3. Vấn đề cần giải quyết

| Tình huống | Hệ quả | Cách FinMate AI xử lý |
|---|---|---|
| Quên ghi tiền gửi xe sau giờ học | Nhiều khoản nhỏ bị bỏ sót | Cho phép ghi nhanh bằng giọng nói và bật lời nhắc cuối ngày. |
| Phải mở biểu mẫu nhiều lần | Người dùng gộp tiền ăn và đi lại vào một mục | Tách từng khoản trong câu rồi cho sửa danh mục riêng. |
| Hóa đơn có cả tổng tiền và tiền khách đưa | AI có thể chọn sai số tiền | Cho xem và sửa số tiền trước khi xác nhận. |
| Chỉ xem số dư vào cuối tháng | Khó nhận ra lúc sắp vượt mức chi | Hiển thị mức sử dụng ngân sách cùng lịch sử và xu hướng tuần. |
| Nhiều người dùng chung hạ tầng | Tra cứu nhầm có thể làm lộ dữ liệu tài chính | Giới hạn truy vấn theo danh tính đã xác thực và kiểm tra quyền sở hữu bản nháp. |

### 4. Trải nghiệm đề xuất

Sau khi đăng nhập, em nhập khoản trợ cấp 120.000 đồng bằng biểu mẫu và đặt ngân sách thử 25.000 đồng. Đây là hai giá trị độc lập. Khoản trợ cấp dùng để tính chênh lệch thu chi, còn ngân sách là mức em muốn tự giới hạn.

1. Em gõ **“Ăn sáng 12 nghìn, gửi xe 8 nghìn”**. Màn hình xem trước cần hiển thị hai dòng, mỗi dòng có số tiền và danh mục riêng.
2. Em kiểm tra ngày và số tiền. Nếu hủy, em có thể mở lại lịch sử để kiểm tra tổng chi ban đầu. Nếu xác nhận, sổ tăng đúng 20.000 đồng.
3. Với sổ ban đầu trống, em còn 100.000 đồng từ khoản thu nhưng chỉ còn 5.000 đồng trong ngân sách. Đây là lúc kiểm tra cảnh báo 80%. Thêm một khoản 5.000 đồng sẽ chạm mốc 100%.

Em chọn kiến trúc serverless vì thao tác ghi sổ thường ngắn, trong khi một tệp âm thanh có thể cần nhiều giây để xử lý. Lambda phục vụ từng yêu cầu, còn tác vụ phiên âm chạy riêng. Đổi lại, ứng dụng phải cho người dùng biết khi nào bản nháp sẵn sàng và tránh gửi lại tệp khi mạng chậm.

### 5. Kiến trúc và luồng dữ liệu

![Kiến trúc FinMate AI với 15 hàm Lambda](../../images/5-Workshop/finmate-ai.png)

Sơ đồ dùng chung với Workshop. Đọc từ trình duyệt, theo mũi tên liền cho yêu cầu trực tiếp và nét đứt cho sự kiện hoặc lịch chạy. Hạ tầng chính ở Singapore (`ap-southeast-1`). Nova Lite dùng hồ sơ suy luận APAC nên cần xét cả các vùng đích khi đánh giá nơi xử lý dữ liệu.

[Ảnh gốc](../../images/5-Workshop/finmate-ai.png) · [Mẫu AWS SAM](https://github.com/ThanhDat2k4/FinMate-AI/blob/898c4992dcc9c229317dab3170e601c0ff484d0f/template.yaml)

| Thành phần | Vai trò và lý do lựa chọn |
|---|---|
| AWS Amplify Hosting | Phục vụ React PWA qua HTTPS để trình duyệt có thể xin quyền dùng micro. |
| Amazon Cognito + Amazon API Gateway | Xác thực JWT trước khi chuyển yêu cầu REST đến mã nghiệp vụ. Chỉ thao tác GET /health cho phép truy cập ẩn danh. |
| AWS Lambda + AWS IAM | Tách tác vụ theo quyền và thời gian xử lý, ví dụ hàm cấp form tải lên và hàm đọc hóa đơn. |
| Amazon DynamoDB | Lưu giao dịch, phiên bản và trạng thái xử lý. Khóa theo người dùng và ngày hỗ trợ truy vấn theo tháng. |
| Amazon S3 | Nhận tệp trực tiếp từ trình duyệt, giảm dữ liệu đi qua API. |
| Amazon Textract + Amazon Transcribe | Đọc trường trên hóa đơn và chuyển giọng nói thành văn bản để xử lý tiếp. |
| Amazon Bedrock | Nova Lite diễn giải cách nói tiếng Việt và chuẩn hóa khoản chi để mã ứng dụng kiểm tra. |
| Amazon EventBridge + Scheduler | Chuyển sự kiện phiên âm đến đúng hàm, kích hoạt nhắc ngày và tổng kết tuần. |
| Amazon CloudWatch + Amazon SNS | Theo dõi lỗi và thời gian chạy. Hai topic tách thông báo người dùng khỏi cảnh báo vận hành. |
| AWS SAM + AWS CloudFormation | Khai báo backend, quyền và nguồn kích hoạt cùng nhau để có thể dựng lại môi trường lab. |

#### Từ yêu cầu đến bản ghi

1. **Đăng nhập.** Trình duyệt gửi JWT. Sau khi API Gateway xác thực, Lambda lấy `sub` làm căn cứ cho khóa `USER#<sub>`.
2. **Ghi tay.** Biểu mẫu gửi khoản thu hoặc chi trực tiếp đến API. Với khoản chi tháng 12, truy vấn dùng tiền tố `EXPENSE#2026-12-` trên khóa sắp xếp của người dùng. Khi có `LastEvaluatedKey`, cần đọc tiếp trang sau.
3. **Văn bản.** Lambda gọi Bedrock trong lượt xử lý yêu cầu. Mã ứng dụng kiểm tra cấu trúc, số tiền và danh mục trước khi trả bản nháp. Gửi lại cùng khóa yêu cầu giúp tìm lại cùng tác vụ.
4. **Hóa đơn.** API cấp form POST ký sẵn trong 300 giây, giới hạn khóa tệp, loại và kích thước. Trình duyệt tải ảnh lên S3. Sự kiện ở `receipts/` gọi Textract qua Lambda, sau đó Bedrock chuẩn hóa dữ liệu. HTTP 204 xác nhận bước tải lên.
5. **Giọng nói.** Tệp ở `voices/` khởi động Transcribe Batch. EventBridge chuyển trạng thái hoàn tất hoặc thất bại đến hai hàm riêng. Trình duyệt hỏi trạng thái khoảng hai giây một lần trong 60 giây. Khi hết thời gian, tra lại mã tác vụ trước khi ghi âm lại.
6. **Xác nhận và báo cáo.** Ở trạng thái `PREVIEW`, người dùng sửa hoặc hủy bản nháp. Khi xác nhận, backend kiểm tra chủ sở hữu và trạng thái trước khi ghi. Báo cáo đọc sổ đã lưu. GSI1 hỗ trợ tổng kết tuần, GSI2 chọn người bật nhắc ngày. Hàm nhắc kiểm tra lại tùy chọn trước khi gửi.

#### Phân công 15 hàm Lambda

| Nhóm | Hàm trong SAM | Nhiệm vụ theo thứ tự |
|---|---|---|
| API | MediaUploadFunction, TextExpenseFunction, JobsFunction | Cấp form tải tệp, phân tích câu, đọc và xác nhận hoặc hủy bản nháp. |
| API | ExpenseCrudFunction, BudgetIncomeCategoryFunction, SummaryExportFunction | Quản lý chi và kiểm tra sức khỏe, quản lý ngân sách/thu/danh mục, tổng hợp và xuất dữ liệu. |
| API | MeFunction, NotificationsFunction, AccountDeleteFunction | Cập nhật hồ sơ, đọc và đánh dấu thông báo, xóa tài khoản. |
| S3 | ReceiptFunction, StartVoiceFunction | Xử lý ảnh, khởi động phiên âm. |
| EventBridge | TranscriptFunction, TranscribeFailedFunction | Xử lý bản phiên âm thành công, ghi trạng thái lỗi khi thất bại. |
| Scheduler | WeeklyAdvisorFunction, DailyReminderFunction | Tổng kết lúc 20:00 Chủ nhật, nhắc lúc 21:00 hằng ngày theo giờ Việt Nam. |

[Chi tiết quyền và luồng xử lý](../5-workshop/5.1-architecture/) · [Ảnh AWS Console](../5-workshop/5.3-backend-deployment/5.3.2-resource-verification/)

### 6. Kế hoạch thực hiện

Mỗi tuần dẫn đến nhật ký tương ứng. Các mốc dưới đây thuộc năm 2026. Em dùng cột cuối để xác định đầu ra cần xem trước khi chuyển sang phần tiếp theo.

| Tuần | Thời gian | Công việc chính | Đầu ra |
|---|---|---|---|
| [13](../1-worklog/1.13-week13/) | 21/09–25/09 | Phân tích cách sinh viên ghi thu chi | Phạm vi MVP và ca nghiệm thu |
| [14](../1-worklog/1.14-week14/) | 28/09–02/10 | Tách yêu cầu trực tiếp, xử lý tệp và lịch chạy | Sơ đồ luồng và ranh giới quyền |
| [15](../1-worklog/1.15-week15/) | 05/10–09/10 | Chuẩn bị công cụ, SAM và DynamoDB | Mẫu hạ tầng và thiết kế khóa |
| [16](../1-worklog/1.16-week16/) | 12/10–16/10 | Nối Cognito với API | Ca gọi có và thiếu token |
| [17](../1-worklog/1.17-week17/) | 19/10–23/10 | Xử lý thu chi, danh mục và ngân sách | Sổ tháng và phép kiểm tra tổng |
| [18](../1-worklog/1.18-week18/) | 26/10–31/10 | Tách nhiều khoản trong câu tiếng Việt | Bản nháp văn bản có thể sửa |
| [19](../1-worklog/1.19-week19/) | 02/11–06/11 | Nối S3 với Textract | Luồng ảnh đến bản nháp |
| [20](../1-worklog/1.20-week20/) | 09/11–13/11 | Xử lý sự kiện Transcribe | Hai nhánh hoàn tất và lỗi |
| [21](../1-worklog/1.21-week21/) | 16/11–21/11 | Nối React PWA với API | Lịch sử và xu hướng tuần |
| [22](../1-worklog/1.22-week22/) | 23/11–27/11 | Kiểm tra ngưỡng và nhắc ngày | Ca kiểm thử với SNS giả lập |
| [23](../1-worklog/1.23-week23/) | 30/11–05/12 | Phát hành tại Singapore và kiểm tra ứng dụng | Bản chạy trên AWS và dự toán |
| [24](../1-worklog/1.24-week24/) | 07/12–11/12 | Rà quyền, chi phí và vận hành | Workshop, demo và hướng dẫn dọn tài nguyên |

### 7. Dự toán ngân sách

**Singapore · 13,05 USD/tháng trước thuế**, tương đương khoảng **156,60 USD/năm** khi nhân mức tháng đã làm tròn với 12. Em dùng kịch bản tháng 11/2026 trong hồ sơ dự án để người đọc có thể đối chiếu với Workshop. Hóa đơn thực tế phụ thuộc mức dùng và hạn mức còn lại của tài khoản.

Giả định 100 người dùng hoạt động trong 30 ngày, 4 Chủ nhật, 40 người bật nhắc và trung bình 20 người đủ điều kiện mỗi ngày. Dự toán tính theo yêu cầu API và đơn vị đọc/ghi. Một giao dịch có thể cần nhiều yêu cầu, nhất là khi trình duyệt hỏi trạng thái tác vụ. Hồ sơ chưa ấn định số giao dịch riêng. Trong bảng, M là một triệu và dấu chấm phân cách phần thập phân, dấu phẩy phân cách hàng nghìn.

| Dịch vụ và nguồn giá | Mức dùng mỗi tháng | Đơn giá và phép tính (USD) | USD/tháng |
|---|---|---|---:|
| [Textract](https://aws.amazon.com/textract/pricing/) | AnalyzeExpense | 1,000 trang × 0.01 | 10.00000 |
| [Transcribe](https://aws.amazon.com/transcribe/pricing/) | Batch · 125 phút | 125 × 60 × 0.0001 | 0.75000 |
| [API Gateway](https://aws.amazon.com/api-gateway/pricing/) | REST | 25,000 × 4.25/M | 0.10625 |
| [Cognito](https://aws.amazon.com/cognito/pricing/) | Essentials · 100 MAU | 0 × 0.015 | 0.00000 |
| [Lambda](https://aws.amazon.com/lambda/pricing/) | x86 · 12,560 GB-s | 50,030 × 0.20/M + 12,560 × 0.0000166667 | 0.21934 |
| [Bedrock](https://aws.amazon.com/bedrock/pricing/) | Nova Lite · 5,400 × (900 token vào + 200 token ra) | 4.86M × 0.081/M + 1.08M × 0.324/M | 0.74358 |
| [S3](https://aws.amazon.com/s3/pricing/) | Standard · 1.50 GB, 2,000 PUT/POST, 3,000 GET | 1.5 × 0.025 + 2 × 0.005 + 0.3 × 0.004 | 0.04870 |
| [DynamoDB](https://aws.amazon.com/dynamodb/pricing/on-demand/) | 22,560 WRU + 107,600 RRU | 22,560 × 0.71/M + 107,600 × 0.1425/M | 0.03135 |
| [Scheduler](https://aws.amazon.com/eventbridge/pricing/) | 30 + 4 | 0 × 1.25/M | 0.00000 |
| [SNS](https://aws.amazon.com/sns/pricing/) | 850 email, dưới 1M yêu cầu | 0 × 2/100,000 + 0 × 0.50/M | 0.00000 |
| [CloudWatch](https://aws.amazon.com/cloudwatch/pricing/) | 1.05 GB ghi, 0.50 GB lưu, 1 cảnh báo | 1.05 × 0.70 + 0.50 × 0.03 + 1 × 0.10 | 0.85000 |
| [Truyền ra Internet](https://aws.amazon.com/ec2/pricing/on-demand/#Data_Transfer) | 0.30 GB | 0 GB tính phí | 0.00000 |
| [Amplify Hosting](https://aws.amazon.com/amplify/pricing/) | 2 GB truyền ra, 0.001 GB lưu | 2 × 0.15 + 0.001 × 0.023 | 0.30002 |

**Cách đọc bảng.** Em dùng giá chuẩn cho Lambda và CloudWatch, với log giữ 14 ngày. Các dòng bằng 0 giả định còn đủ hạn mức cho Cognito, 34 lượt Scheduler, SNS và 0,30 GB truyền ra. Dung lượng DynamoDB giả định 0,25 GB cho bảng và 0,001 GB cho GSI2 cũng nằm trong hạn mức. Bảng chưa trừ AWS Credits. Khi hết Free Tier, cần tính lại phần vượt theo tài khoản. Chi phí tạo chỉ mục lần đầu, phục hồi theo thời điểm (PITR), số lần thử lại vượt dự kiến và thuế nằm ngoài dự toán.

**Khoản nên tối ưu trước.** Riêng 1.000 trang hóa đơn đã chiếm 10 USD. Nếu chỉ xử lý 500 trang và giữ các biến khác cố định, dự toán còn khoảng 8,05 USD/tháng. Vì vậy em ưu tiên nhập chữ cho khoản đơn giản, mở lại bản nháp trước khi tải lại ảnh và theo dõi số trang. Hệ thống giới hạn 30 tác vụ AI mỗi người mỗi ngày. Em đề xuất đặt cảnh báo AWS Budgets theo chi phí thực tế và dự báo, rồi đối chiếu Cost Explorer theo dịch vụ sau buổi lab.

[Dự toán gốc](https://github.com/ThanhDat2k4/FinMate-AI/blob/898c4992dcc9c229317dab3170e601c0ff484d0f/docs/cost.md) · [Đối chiếu Workshop](../5-workshop/5.5-testing-and-monitoring/5.5.2-cost-and-well-architected/) · [AWS Pricing Calculator](https://calculator.aws/)

### 8. Rủi ro và phương án giảm thiểu

Em đánh giá định tính theo tình huống sử dụng trong workshop. Em ưu tiên hai lỗi có thể ảnh hưởng trực tiếp đến người dùng là lộ dữ liệu và ghi sai số tiền.

| Rủi ro | Khả năng | Ảnh hưởng | Biện pháp hiện có và việc cần kiểm tra |
|---|---|---|---|
| AI tách sai số tiền hoặc danh mục | Vừa | Cao | Cho sửa nháp. Thử câu có hai số tiền và câu thiếu đơn vị. |
| Ảnh mờ, nhiều dòng tổng | Vừa | Cao | So với hóa đơn gốc, chụp lại hoặc ghi tay khi thiếu dữ liệu. |
| Tiếng ồn làm sai bản phiên âm | Vừa | Vừa | Kiểm tra số tiền trước khi lưu. Bổ sung ca thử micro ở nơi đông người. |
| Phiên âm chậm hoặc hết hạn mức | Vừa | Vừa | Tra mã tác vụ, kiểm tra trạng thái FAILED và chỉ thử lại có giới hạn. |
| Gửi lại khi mất mạng | Vừa | Cao | Dùng lại khóa yêu cầu. Kiểm tra lần xác nhận thứ hai trả 409 và tổng chi giữ nguyên. |
| Đọc chéo tài khoản hoặc cấp dư quyền IAM | Thấp | Cao | Thử hai tài khoản, rà quyền từng hàm theo tài nguyên và che JWT trong ảnh minh chứng. |
| Sổ đã lưu nhưng gửi SNS lỗi | Vừa | Vừa | Kiểm tra bản ghi trước khi thử lại. Đề xuất tách việc gửi lại thông báo khỏi thao tác ghi tiền. |
| OCR và log tăng chi phí | Vừa | Cao | Theo dõi số trang, giới hạn tác vụ và rà thời gian lưu log. |
| Sai cấu hình giữa frontend và API | Vừa | Cao | So khớp URL, Region, app client và CORS với đầu ra stack. Kiểm tra đăng nhập và API sau mỗi lần phát hành. |
| Xóa nhầm dữ liệu hoặc bỏ sót tài nguyên | Thấp | Cao | Xác nhận tài khoản và tên stack lab, đợi tác vụ kết thúc, kiểm kê S3, Amplify và log trước và sau khi xóa. |

### 9. Đánh giá theo AWS Well-Architected

| Trụ cột | Thiết kế hiện tại | Bước đánh giá tiếp theo |
|---|---|---|
| Vận hành | SAM quản lý backend. TextErrorsAlarm theo dõi tổng Errors của TextExpenseFunction từ 1 lỗi trong 5 phút. | Bổ sung giám sát API 5XX vì hàm có thể trả HTTP 500 mà Lambda vẫn ghi nhận lượt chạy thành công. |
| Bảo mật | JWT, khóa theo sub, S3 riêng tư và form ký có thời hạn. | Thử truy cập job của tài khoản khác và rà vùng suy luận Bedrock được phép. |
| Độ tin cậy | Trạng thái job và điều kiện phiên bản bảo vệ thao tác ghi. | Diễn tập phục hồi dữ liệu và đo thời gian trước khi cam kết thời gian khôi phục. |
| Hiệu năng | Tải thẳng lên S3, phiên âm bất đồng bộ, DynamoDB theo nhu cầu. | Đo độ trễ theo kích thước tệp, kiểm tra phân trang và Throttles trước khi điều chỉnh bộ nhớ Lambda. |
| Chi phí | Giới hạn tác vụ AI và lưu log 14 ngày. | So số trang OCR và token dùng thực tế với dự toán từng tháng. |
| Bền vững | Thu cạnh dài ảnh về tối đa 2.000 px, giới hạn ghi âm 60 giây. S3 đặt vòng đời 180 ngày cho ảnh và âm thanh, 7 ngày cho bản phiên âm. | Đo dung lượng truyền và số lượt tải lại, rà thời gian lưu theo nhu cầu sử dụng. |

### 10. Kết quả mong đợi và minh chứng

Người học có thể dựng backend từ mã nguồn, kết nối giao diện, kiểm tra một khoản chi từ lúc nhập đến khi lên báo cáo và dọn môi trường thử. Em dùng các kết quả sau làm mốc đối chiếu khi chạy lại.

| Phạm vi kiểm tra | Kết quả trong hồ sơ dự án |
|---|---|
| Cục bộ và giả lập | 76 ca pytest đạt trên Python 3.12. Ca SNS giả lập kiểm tra mốc 80%, 100% và bộ lọc người nhận. Việc thư đến hộp thư cần kiểm tra riêng. |
| API trên AWS | Thiếu token trả 401. Xác nhận lại cùng job trả 409. Trong lượt kiểm tra riêng, thu 120.000 đồng và chi 30.000 đồng cho chênh lệch 90.000 đồng. |
| Tệp mẫu | Từ lúc S3 phản hồi đến khi API trả nháp, ảnh JPEG mất 6,2 giây và WebM tổng hợp mất 16,6 giây. Đây là hai lần đo riêng lẻ. |
| Trình duyệt | Trên Chrome và Amplify, lượt thử gồm đăng nhập, thêm thu chi, mở xu hướng, xem rồi hủy bản nháp hóa đơn 40.000 đồng. |

[Chuẩn bị](../5-workshop/5.2-prerequisites/) · [Triển khai SAM](../5-workshop/5.3-backend-deployment/5.3.1-sam-deployment/) · [Giao diện và demo](../5-workshop/5.4-frontend-and-features/) · [Kiểm thử và CloudWatch](../5-workshop/5.5-testing-and-monitoring/) · [Dọn tài nguyên](../5-workshop/5.6-resource-cleanup/)

### 11. Hướng phát triển

Em muốn thử các câu có cách nói tắt như “hai lăm nghìn”, hóa đơn bị gấp và bản ghi ở căn tin. Với mỗi nhóm, em sẽ đếm số bản nháp cần sửa số tiền, danh mục hoặc ngày. Nếu phần lớn lỗi nằm ở ảnh mờ, em sẽ ưu tiên hướng dẫn chụp lại trước khi cân nhắc đổi mô hình. Về vận hành, em đề xuất cảnh báo khi tác vụ chờ quá lâu và cơ chế gửi lại thông báo có kiểm soát.

### 12. Kết luận

Với ví dụ đầu bài, em muốn người dùng tìm lại được cả bữa sáng lẫn tiền gửi xe và hiểu vì sao ứng dụng báo đã dùng 80% ngân sách. Đó cũng là cách em đánh giá tính khả thi của FinMate AI trong workshop. Từ một câu nhập ngắn, người học có thể lần theo yêu cầu qua API, kiểm tra dữ liệu đã lưu và giải thích chi phí của từng cách nhập.

### 13. Tài liệu tham khảo

- [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)
- [API Gateway + Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [DynamoDB Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · [Bedrock inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html)
- [AWS Architecture Center](https://aws.amazon.com/architecture/) · [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) · [Serverless Applications Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html)
- [AWS Price List](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/index.json) · [AWS Free Tier](https://aws.amazon.com/free/) · [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/)
