---
title : "Giao diện và bản demo"
date : 2024-01-01 
weight : 4 
chapter : false
pre : " <b> 5.4. </b> "
---

# Kết nối React PWA với stack lab

#### Lab 5 · 8 phút · Chạy trên máy cá nhân

1. Trong phiên Lab 4, lấy URL và thử hai đường dẫn trước khi đăng nhập. `/health` phải trả 200, còn `/me` thiếu token phải trả 401. Đối chiếu `ApiEndpoint` ở CloudFormation nếu gặp 403.

~~~powershell
$api = ($o | Where-Object OutputKey -eq ApiEndpoint).OutputValue
curl.exe -i "$api/health"
curl.exe -i "$api/me"
curl.exe -i -X OPTIONS "$api/me" -H "Origin: http://localhost:5175" -H "Access-Control-Request-Method: GET" -H "Access-Control-Request-Headers: authorization"
if (!(Test-Path frontend/.env.local)) { Copy-Item frontend/.env.example frontend/.env.local }
~~~

2. Kiểm tra preflight cho phép origin trên. Điền giá trị thật từ Outputs vào `frontend/.env.local` theo bảng. Vite đưa các biến này vào mã trình duyệt, chỉ điền định danh công khai.

| Vite | CloudFormation |
|---|---|
| `VITE_V5_API_URL` | ApiEndpoint (…/prod) |
| `VITE_V5_USER_POOL_ID` | UserPoolId |
| `VITE_V5_USER_POOL_CLIENT_ID` | UserPoolClientId |

3. Chạy lệnh sau, mở `http://localhost:5175` và kiểm tra trang đăng nhập. Khởi động lại Vite sau mỗi lần đổi biến. Nếu cổng bận, giải phóng đúng cổng để giữ origin đã cấu hình.

~~~powershell
npm.cmd run dev --prefix frontend
~~~

<!-- S09 health and unauthorized me -->

<figure align="center">
  <a href="../../../images/5-Workshop/5.4-Frontend-and-Features/api-gateway.png"><img src="../../../images/5-Workshop/5.4-Frontend-and-Features/api-gateway.png" alt="API Gateway hiển thị REST API của FinMate AI ở trạng thái Available tại Singapore." width="1000" loading="lazy"></a>
  <figcaption><em>API Gateway hiển thị REST API của FinMate AI ở trạng thái Available tại Singapore.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../images/5-Workshop/5.4-Frontend-and-Features/finmate-sign-in.png"><img src="../../../images/5-Workshop/5.4-Frontend-and-Features/finmate-sign-in.png" alt="Màn hình đăng nhập FinMate AI trên bản web do Amplify Hosting phân phối." width="1000" loading="lazy"></a>
  <figcaption><em>Màn hình đăng nhập FinMate AI trên bản web do Amplify Hosting phân phối.</em></figcaption>
</figure>

#### Lab 6 · 8 phút · Đưa bản thử lên Amplify Hosting nếu cần

1. Sau khi chạy được trên máy, dừng Vite bằng Ctrl+C. Tạo gói có `index.html` ngay ở thư mục gốc. Dùng tên ZIP mới nếu đã có tệp.

~~~powershell
npm.cmd run build --prefix frontend
Compress-Archive -Path frontend/dist/* -DestinationPath finmate-lab.zip
~~~

2. Trong Amplify → Create new app, chọn triển khai thủ công, tạo ứng dụng lab và tải ZIP. Ở Rewrites and redirects, áp dụng [quy tắc SPA của Amplify](https://docs.aws.amazon.com/amplify/latest/userguide/redirect-rewrite-examples.html) để viết lại đường dẫn ứng dụng về `/index.html` với mã 200, giữ nguyên JS, CSS và ảnh.
3. Chạy lại `sam deploy --guided --stack-name finmate-lab --region ap-southeast-1`. Giữ email và các tùy chọn Lab 3, đổi `AppOrigin` sang origin HTTPS của ứng dụng lab, không kèm đường dẫn hoặc dấu gạch cuối. Duyệt thay đổi sau khi kiểm tra.
4. Đợi `UPDATE_COMPLETE` và Amplify báo triển khai thành công. Tải lại một trang con, rồi thử đăng nhập và tải ảnh ở các bài sau. Khi quay về localhost, đặt lại origin và triển khai lại. Nếu chỉ trang chủ mở được, kiểm tra rewrite.

<!-- S10 Amplify deployment -->

<figure align="center">
  <a href="../../../images/5-Workshop/5.4-Frontend-and-Features/amplify-production.png"><img src="../../../images/5-Workshop/5.4-Frontend-and-Features/amplify-production.png" alt="Amplify Hosting hiển thị trạng thái Deployed cho nhánh production của FinMate AI." width="1000" loading="lazy"></a>
  <figcaption><em>Amplify Hosting hiển thị trạng thái Deployed cho nhánh production của FinMate AI.</em></figcaption>
</figure>

#### Tài liệu tham khảo

[Amplify – Manual deploys](https://docs.aws.amazon.com/amplify/latest/userguide/manual-deploys.html) · [API Gateway – CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html)

---

[Workshop](../) · Tiếp theo → [Lab 7 · Thu chi thủ công](../5.4-frontend-and-features/5.4.1-manual-transactions/)
