---
title : "Lab 3 · Triển khai SAM"
date : 2024-01-01 
weight : 1
chapter : false
pre : " <b> 5.3.1 </b> "
---

# Tạo stack riêng trong 10 phút

1. Sau Lab 2, mở S3 và kiểm tra tên `finmate-v5-<accountId>-ap-southeast-1`. Nếu đã có bucket này, chuyển sang tài khoản lab khác. Đổi tên stack không giải quyết trùng tên bucket. Không xóa bucket đang dùng.
2. Kiểm tra lại tài khoản, sao chép cấu hình mẫu nếu chưa có rồi bắt đầu triển khai tương tác.

~~~powershell
aws sts get-caller-identity
if (!(Test-Path samconfig.toml)) { Copy-Item samconfig.toml.example samconfig.toml }
sam deploy --guided --stack-name finmate-lab --region ap-southeast-1
~~~

3. Chọn `AppOrigin` là `http://localhost:5175`. Với `AlertEmail`, nhập email vận hành thử hoặc để trống nếu không thử email. Giữ `resolve_s3` để SAM quản lý gói, yêu cầu xác nhận change set và cho phép tạo vai trò bằng `CAPABILITY_IAM`. Giữ rollback. Xem kỹ mọi cảnh báo endpoint công khai.
4. Chỉ duyệt nếu thay đổi đúng stack lab. Trong CloudFormation → Events, chờ `CREATE_COMPLETE`. Nếu thấy rollback, tìm sự kiện `CREATE_FAILED` đầu tiên có nguyên nhân cụ thể. Nếu đã nhập email, mở thư SNS để xác nhận đăng ký.

<!-- S02 CloudFormation Events -->

<figure align="center">
  <a href="../../../../images/5-Workshop/5.3.1-SAM-Deployment/stack-status.png"><img src="../../../../images/5-Workshop/5.3.1-SAM-Deployment/stack-status.png" alt="Stack đang chạy đã được cập nhật thành công (UPDATE_COMPLETE)." width="1000" loading="lazy"></a>
  <figcaption><em>Stack đang chạy đã được cập nhật thành công (UPDATE_COMPLETE).</em></figcaption>
</figure>

#### Tài liệu tham khảo

[SAM deploy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html) · [CloudFormation – Change sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)

---

[Workshop](../../) · Tiếp theo → [Lab 4 · Kiểm kê tài nguyên](../../5.3-backend-deployment/5.3.2-resource-verification/)
