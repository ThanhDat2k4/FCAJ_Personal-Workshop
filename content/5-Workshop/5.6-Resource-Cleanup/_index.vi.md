---
title : "Dọn dẹp tài nguyên"
date : 2024-01-01
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

# Dọn môi trường thực hành

Chỉ thực hiện trên stack thử do bạn tạo. Xóa stack có thể làm mất dữ liệu, người dùng và lịch sử log. Lưu minh chứng đã che thông tin nhạy cảm trước khi tiếp tục.

1. Dừng Vite và các lượt tải lên. Xác minh lại tài khoản, Region, stack và BucketName. Nếu có bất kỳ tài nguyên dùng chung hoặc không rõ nguồn gốc, dừng lại.

~~~powershell
aws sts get-caller-identity
aws cloudformation describe-stacks --stack-name finmate-lab --region ap-southeast-1 --query "Stacks[0].[StackId,Outputs]"
aws cloudformation list-stack-resources --stack-name finmate-lab --region ap-southeast-1 --output table
~~~

2. Nếu làm Lab 6, vào Amplify → ứng dụng lab → App settings và xóa riêng ứng dụng thử. Đợi job đang chạy kết thúc. Trong Transcribe, chỉ xóa lịch sử job có ID khớp các lần thử của bạn.
3. Mở S3 → bucket khớp Output → Empty. Kiểm tra cả phiên bản và delete marker nếu từng bật versioning. Xác nhận bucket trống. Không làm trống bucket triển khai dùng chung của SAM.
4. Trong thư mục dự án, chạy lệnh tương tác dưới đây. Đọc kỹ tên stack và các gói SAM đề nghị xóa trước khi xác nhận.

~~~powershell
sam delete --stack-name finmate-lab --region ap-southeast-1
~~~

5. Trong CloudFormation, lọc Deleted để kiểm tra `DELETE_COMPLETE`. Nếu `DELETE_FAILED`, đọc Events, xử lý đúng tài nguyên còn vướng rồi thử lại. So danh sách đã lưu với S3, DynamoDB, Cognito, Lambda, API Gateway, Scheduler, EventBridge, SNS và CloudWatch. Rà lại log, alarm, subscription, gói triển khai còn sót và chi phí sau khi Billing cập nhật.

<!-- S26 CloudFormation DELETE_COMPLETE -->

#### Tài liệu tham khảo

[S3 – Empty bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html) · [SAM delete](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-delete.html) · [CloudFormation – Delete stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html)

---

[Workshop](../)
