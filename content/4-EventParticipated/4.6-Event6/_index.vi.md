---
title: "AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City"
date: 2026-12-05
weight: 6
chapter: false
pre: " <b> 4.6. </b> "
---


## Thông tin sự kiện

- **Tên sự kiện:** AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City
- **Thời gian:** 09:00 ngày 05/12/2026
- **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, Thành phố Hồ Chí Minh
- **Vai trò:** Người tham dự và thí sinh phần thi thực hành Build Time
- **Đơn vị tổ chức:** AWS Student Builder Group tại HUFLIT, First Cloud AI Journey và cộng đồng AWS Vietnam
- **Hình thức:** Watch Party + Tech Talk + 90-minute Build Challenge với Kiro

## Tổng quan sự kiện

Tại buổi Watch Party ở TP.HCM, em theo dõi những điểm nổi bật về Kiro tại AWS re:Invent 2026. Phần chia sẻ về AI-SDLC đặt ra một câu hỏi mà em có dịp tự trả lời ngay trong buổi sáng hôm đó. Khi AI có thể viết mã rất nhanh, làm sao biết ứng dụng đã đáp ứng đúng đề bài?

Em tham gia **Build Time** với tư cách thí sinh cá nhân. Trong 90 phút, em dùng Kiro Crew theo quy trình Agent Works để xây dựng một cửa hàng trực tuyến cho Take Ownership.

## Chương trình sự kiện

Theo agenda được công bố, chương trình bao gồm:

| Thời gian | Hoạt động |
|---|---|
| 09:00 | Opening Remarks |
| 09:10 | Watch Party – Highlights of the Kiro Session at AWS re:Invent 2026 |
| 09:25 | Tech Talk: Kiro and AI-SDLC |
| 09:45 | Công bố Full-Stack App Build Challenge |
| 09:55 | Build Time – Mini Hackathon với Kiro trong 90 phút |
| 11:25 | Lucky Spin / thời gian tổng hợp kết quả |
| 11:40 | Awards Ceremony & Closing |

Agenda ngắn nhưng tập trung. Phần lý thuyết được giữ vừa đủ để dành phần lớn thời gian cho hoạt động build.

## Watch Party – Kiro tại AWS re:Invent 2026

Phần đầu giúp người tham dự cập nhật cách AWS đang phát triển trải nghiệm xây dựng phần mềm với AI.

Kiro không chỉ được sử dụng như autocomplete. Cách tiếp cận được nhấn mạnh là dùng AI trong cả lifecycle: từ requirement, specification, planning, implementation đến verification.

Điều em thấy quan trọng là **AI-SDLC không phải “AI tự viết toàn bộ phần mềm”**. Giá trị chính là AI hỗ trợ tăng tốc từng bước, trong khi developer vẫn kiểm soát requirement, quyết định kiến trúc và xác minh kết quả.

## Tech Talk – Kiro và AI-SDLC

### Requirement trước khi code

Một trong những bài học nổi bật là chất lượng output phụ thuộc nhiều vào chất lượng requirement.

Nếu yêu cầu chỉ là “tạo một website bán hàng”, AI phải tự đoán rất nhiều thứ: data model, business rule, flow, validation và UI. Kết quả có thể chạy nhưng không đúng mong muốn.

Ngược lại, nếu requirement xác định rõ entity, rule, flow và acceptance criteria, AI có thể tạo output nhất quán hơn.

Em rút ra rằng khi dùng AI coding tool, kỹ năng viết spec ngày càng quan trọng.

### Planning và decomposition

Một application full-stack gồm nhiều phần: frontend, backend, database, API, validation, test và deployment.

Thay vì yêu cầu AI xử lý tất cả trong một bước không kiểm soát, có thể chia thành các task rõ ràng và xác định dependency giữa chúng.

Cách làm này tương tự project management trong một đội kỹ thuật, chỉ khác là AI Agent có thể đảm nhiệm một phần execution.

### Verification

Một hệ thống được AI sinh code nhanh vẫn cần kiểm thử.

Developer cần:

- Chạy unit test.
- Chạy integration test.
- Kiểm tra browser.
- Thử luồng người dùng thật.
- Xem log và error.
- Kiểm tra rule về stock, validation và trạng thái dữ liệu.

Điều này liên kết với tư duy “evidence over confidence” em đã gặp ở các sự kiện trước: AI nói rằng “done” không phải bằng chứng hệ thống đúng.

## Full-Stack App Build Challenge – Take Ownership

Take Ownership bán laptop, điện thoại và máy tính bảng tân trang. Trước đây, cửa hàng nhận đơn qua tin nhắn và lưu thông tin từng thiết bị trong bảng tính. Bài thi của em là xây dựng một webshop full-stack để khách tự chọn máy và chủ cửa hàng quản lý đơn.

### Cửa hàng và giỏ hàng

Em xây dựng chức năng tìm theo tên, lọc theo loại thiết bị và hạng ngoại hình. Khách có thể xem chi tiết, chọn số lượng, sửa giỏ hàng và đặt đơn.

### Thông tin tình trạng thiết bị

Với hai chiếc điện thoại cùng mẫu, giá bán chưa đủ để quyết định chọn máy nào. Em hiển thị hạng ngoại hình và phần trăm sức khỏe pin ngay trên danh sách. Trang chi tiết giải thích từng hạng và cho biết số lượng còn lại.

### Quản trị

Em làm trang quản lý sản phẩm và đơn hàng. Chủ cửa hàng có thể thêm, sửa sản phẩm, cập nhật trạng thái đơn và theo dõi những mặt hàng sắp hết.

### Quy tắc nghiệp vụ

Khi nhận đơn, API kiểm tra số lượng còn lại và trừ kho. Nếu chủ cửa hàng hủy đơn, hệ thống cộng lại đúng số lượng đã đặt. Phí giao hàng là 30.000 đồng khi tiền hàng dưới 500.000 đồng. Từ 500.000 đồng, khách được miễn phí giao hàng.

## Công nghệ em sử dụng

- **Giao diện:** React, TypeScript và Vite
- **Backend:** Python và FastAPI
- **Cơ sở dữ liệu:** SQLite qua SQLAlchemy
- **Công cụ phát triển:** Kiro Crew theo quy trình Agent Works
- **Quản lý mã nguồn:** Git và GitHub

Một ví dụ trong bài của em là luồng đặt hàng. Giao diện gửi sản phẩm và số lượng đến `POST /api/orders`. Backend tính lại tiền hàng và phí giao hàng trước khi lưu đơn vào SQLite.

## Điều em học được khi tham gia Build Time

Lúc mới bắt đầu, em gặp chút khó khăn khi dùng Kiro Crew để vibe coding. Khi dần quen với công cụ, em thấy dễ đánh giá kết quả hơn nếu diễn đạt yêu cầu bằng một tình huống mua hàng cụ thể.

### Viết yêu cầu có thể kiểm tra

Chẳng hạn, câu “miễn phí vận chuyển cho đơn lớn” vẫn để ngỏ cách tính. Với đề này, chỉ cần so sánh hai giỏ hàng trị giá 499.999 đồng và 500.000 đồng là có thể kiểm tra cách xử lý ngay tại ngưỡng miễn phí.

### Ưu tiên phần bắt buộc

Từ 09:55 đến 11:25, em có 90 phút làm bài độc lập. Thứ tự ưu tiên em rút ra cho một bài thi như vậy là:

1. Hoàn thiện luồng chọn máy, thêm vào giỏ và đặt đơn.
2. Đối chiếu đơn và tồn kho ở trang quản trị.
3. Dành thời gian kiểm tra bài trước khi nộp.
4. Chỉ mở rộng tính năng khi luồng chính đã ổn định.

### Quản lý thời gian và lượt dùng Kiro

Mỗi lần yêu cầu Kiro sửa lại đều tốn thời gian và credit. Em thấy một ví dụ có dữ liệu đầu vào và kết quả mong đợi hữu ích hơn một mô tả dài nhưng thiếu điều kiện cụ thể.

### Đọc lại mã do AI tạo

Nếu chỉ nhìn thông báo đặt hàng thành công, em vẫn chưa biết số lượng tồn có đúng hay không. Em cần đối chiếu cả dữ liệu sau khi đặt và sau khi hủy đơn.

## Tư duy “Take Ownership”

Tên challenge cũng tạo ra một liên hệ thú vị với tư duy engineering.

Khi dùng AI, developer vẫn phải **take ownership**:

- Ownership của requirement.
- Ownership của kiến trúc.
- Ownership của code do AI tạo.
- Ownership của test.
- Ownership của bug.
- Ownership của chi phí.
- Ownership của trải nghiệm người dùng.

Đây là điểm em thấy kết nối rất tốt với Fireside Chat cùng Dr. Werner Vogels trước đó: AI là công cụ, không phải nơi chuyển trách nhiệm.

## Networking và Community

Ngoài phần build, sự kiện là cơ hội gặp gỡ các bạn đang học Cloud, AI và Software Engineering.

Không khí mini hackathon tạo điều kiện trao đổi tự nhiên hơn vì mọi người cùng giải một bài toán. Có thể quan sát nhiều cách tiếp cận khác nhau cho cùng một requirement, từ đó học thêm về cách chia task, viết spec và kiểm thử.

Em nhận ra community event có giá trị không chỉ ở speaker mà còn ở việc học từ những người ngồi cùng phòng.

## Trải nghiệm cá nhân

Ở những sự kiện trước, em thường nghe diễn giả nói về AI hỗ trợ phát triển phần mềm. Lần này, em là người phải quyết định khi nào một chức năng đã đủ tốt để chuyển sang phần tiếp theo. Đó là điều em nhớ nhất sau 90 phút làm bài.

## Áp dụng vào phát triển phần mềm

Từ trải nghiệm với Kiro Crew và quy trình Agent Works, em muốn áp dụng cách phát triển dựa trên đặc tả (Spec-driven Development) trong từng bước của AI-SDLC.

1. Trước khi viết mã, em sẽ mô tả thao tác của người dùng, kết quả mong đợi và một trường hợp dễ gây lỗi.
2. Khi viết prompt cho Kiro Crew, em sẽ nêu rõ phần cần sửa, những hành vi cần giữ nguyên và tiêu chí để kiểm tra kết quả.
3. Nếu thời gian có hạn, em sẽ ưu tiên luồng chính và dành riêng thời gian để đọc lại mã, chạy thử và sửa lỗi.
4. Em sẽ đối chiếu kết quả với đặc tả. Chẳng hạn, nếu người dùng bấm nút gửi hai lần liên tiếp, hệ thống chỉ được tạo một đơn hàng.

## Kết quả và giá trị đạt được

**Em đã hoàn thành đầy đủ các chức năng được yêu cầu và nộp bài thành công trong 90 phút.** Qua lần đầu còn lúng túng với Kiro Crew, em học được cách phân bổ thời gian cho cả việc viết mã lẫn kiểm tra các quy tắc mà khách hàng và chủ cửa hàng cùng phụ thuộc vào.

[Bài thi Take Ownership trên GitHub](https://github.com/ThanhDat2k4/take-ownership-Thanhdat)

## Những bài học chính

- Requirement và spec rõ ràng quan trọng hơn việc viết prompt thật dài nhưng thiếu cấu trúc.
- AI có thể tăng tốc implementation nhưng developer vẫn quyết định và chịu trách nhiệm.
- Trong challenge có giới hạn thời gian, cần hoàn thành core requirement trước.
- Test và manual verification vẫn cần thiết dù code được sinh bằng AI.
- Commit theo milestone giúp giảm rủi ro.
- AI credit, thời gian và context đều là resource cần quản lý.
- AI-SDLC hiệu quả khi kết hợp automation với review và ownership của con người.
- Community build challenge là môi trường tốt để học nhanh vì có thể so sánh nhiều cách giải cho cùng một bài toán.

## Hình ảnh sự kiện

![Người tham dự ngồi bên laptop và một nhóm chụp ảnh ở phía trước hội trường](../../../images/4-EventParticipated/4.6-Event6/aws-reinvent-watch-build-party.jpg)

*Không khí tại sự kiện AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City, với sự tham gia của các thành viên First Cloud AI Journey và cộng đồng AWS.*

![Ba thí sinh chụp ảnh cùng nhau bên dãy laptop tại khu vực thi Build Time](../../../images/4-EventParticipated/4.6-Event6/aws-reinvent-build-time.jpg)

*Em chụp ảnh lưu niệm cùng các bạn tại khu vực thi Build Time, nơi em tham gia thử thách xây dựng webshop full-stack Take Ownership trong 90 phút bằng Kiro Crew và quy trình Agent Works.*
