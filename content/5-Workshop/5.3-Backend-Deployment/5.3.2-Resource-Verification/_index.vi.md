---
title : "Lab 4 · Kiểm kê tài nguyên"
date : 2024-01-01 
weight : 2
chapter : false
pre : " <b> 5.3.2 </b> "
---

# Đối chiếu stack với sơ đồ · 7 phút

1. Khi Lab 3 hoàn tất, lấy Outputs và đếm Lambda theo stack. Tên stage `prod` do template đặt ngay cả khi bạn tạo stack lab.

~~~powershell
$stack = "finmate-lab"
$o = (aws cloudformation describe-stacks --stack-name $stack --output json | ConvertFrom-Json).Stacks[0].Outputs
$o | Format-Table OutputKey,OutputValue
aws cloudformation list-stack-resources --stack-name $stack --query "length(StackResourceSummaries[?ResourceType=='AWS::Lambda::Function'])" --output json
~~~

2. Mở CloudFormation → Resources và lần theo Physical ID. Đối chiếu từng dòng sau.

| Nơi kiểm tra | Dấu hiệu mong đợi |
|---|---|
| Lambda | 15 hàm thuộc stack, đối chiếu tên logic tại [Kiến trúc và luồng dữ liệu](../../5.1-architecture/) |
| API Gateway → Resources, Stages | 26 thao tác ngoài OPTIONS, stage prod, /me dùng Cognito |
| Cognito | User pool và app client khớp Outputs |
| DynamoDB → Indexes | Bảng và GSI1, GSI2 đều ACTIVE |
| S3 → Permissions, Properties, Management | Chặn công khai, SSE-S3, hai thông báo tạo tệp, ba quy tắc vòng đời |
| EventBridge, Scheduler | Hai rule Transcribe và hai lịch đang bật |
| SNS, CloudWatch | Hai topic và một alarm cho hàm văn bản |

3. Nếu số lượng lệch, kiểm tra vùng, bộ lọc stack và trạng thái triển khai trước khi sửa cấu hình. Amplify được tạo riêng ở Lab 6.

<!-- S03 Outputs | S04 Lambda | S05 API Gateway | S06 Cognito | S07 DynamoDB | S08 S3 -->

<figure align="center">
  <a href="../../../../images/5-Workshop/5.3.2-Resource-Verification/dynamodb-indexes.png"><img src="../../../../images/5-Workshop/5.3.2-Resource-Verification/dynamodb-indexes.png" alt="Trong mục Global secondary indexes, GSI1 và GSI2 đều ở trạng thái Active." width="1000" loading="lazy"></a>
  <figcaption><em>Trong mục Global secondary indexes, GSI1 và GSI2 đều ở trạng thái Active.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../../images/5-Workshop/5.3.2-Resource-Verification/expense-table.png"><img src="../../../../images/5-Workshop/5.3.2-Resource-Verification/expense-table.png" alt="ExpenseTable là bảng DynamoDB dùng chung trong stack." width="1000" loading="lazy"></a>
  <figcaption><em>ExpenseTable là bảng DynamoDB dùng chung trong stack.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../../images/5-Workshop/5.3.2-Resource-Verification/media-bucket.png"><img src="../../../../images/5-Workshop/5.3.2-Resource-Verification/media-bucket.png" alt="MediaBucket lưu tệp hóa đơn, âm thanh và bản chép lời." width="1000" loading="lazy"></a>
  <figcaption><em>MediaBucket lưu tệp hóa đơn, âm thanh và bản chép lời.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../../images/5-Workshop/5.3.2-Resource-Verification/stack-outputs.png"><img src="../../../../images/5-Workshop/5.3.2-Resource-Verification/stack-outputs.png" alt="Năm trường Outputs của stack. Em đã che các giá trị trước khi chia sẻ." width="1000" loading="lazy"></a>
  <figcaption><em>Năm trường Outputs của stack. Em đã che các giá trị trước khi chia sẻ.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../../images/5-Workshop/5.3.2-Resource-Verification/lambda-functions.png"><img src="../../../../images/5-Workshop/5.3.2-Resource-Verification/lambda-functions.png" alt="CloudFormation liệt kê đủ 15 hàm Lambda của FinMate AI sau khi lọc theo loại tài nguyên." width="1000" loading="lazy"></a>
  <figcaption><em>CloudFormation liệt kê đủ 15 hàm Lambda của FinMate AI sau khi lọc theo loại tài nguyên.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../../images/5-Workshop/5.3.2-Resource-Verification/api-gateway-stage.png"><img src="../../../../images/5-Workshop/5.3.2-Resource-Verification/api-gateway-stage.png" alt="REST API, bản triển khai và stage prod của FinMate AI trong CloudFormation." width="1000" loading="lazy"></a>
  <figcaption><em>REST API, bản triển khai và stage prod của FinMate AI trong CloudFormation.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../../images/5-Workshop/5.3.2-Resource-Verification/cognito-resources.png"><img src="../../../../images/5-Workshop/5.3.2-Resource-Verification/cognito-resources.png" alt="UserPool và UserPoolClient là hai tài nguyên Cognito cần đối chiếu với Outputs." width="1000" loading="lazy"></a>
  <figcaption><em>UserPool và UserPoolClient là hai tài nguyên Cognito cần đối chiếu với Outputs.</em></figcaption>
</figure>

#### Tài liệu tham khảo

[CloudFormation – Outputs](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [S3 – Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)

---

[Workshop](../../) · Tiếp theo → [Giao diện và bản demo](../../5.4-frontend-and-features/)
