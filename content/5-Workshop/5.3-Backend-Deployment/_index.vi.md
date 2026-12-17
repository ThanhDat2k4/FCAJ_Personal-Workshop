---
title : "Chuẩn bị mã nguồn"
date : 2024-01-01 
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

# Kiểm tra trước khi tạo tài nguyên

#### Lab 1 · 5 phút · Chọn đúng phiên bản và tài khoản

1. Hoàn tất [Điều kiện tiên quyết](../5.2-prerequisites/). Mở PowerShell tại thư mục làm việc mới và tải phiên bản dùng trong bài.

~~~powershell
git clone https://github.com/ThanhDat2k4/FinMate-AI.git
Set-Location FinMate-AI
git switch --detach 898c4992dcc9c229317dab3170e601c0ff484d0f
git rev-parse --short HEAD
py -3.12 --version
node --version
npm.cmd --version
aws --version
sam --version
~~~

2. Thay `your-lab-profile` bằng profile đã cấu hình. Nếu dùng IAM Identity Center, chạy `aws sso login --profile your-lab-profile` trước.

~~~powershell
$env:AWS_PROFILE = "your-lab-profile"
$env:AWS_REGION = "ap-southeast-1"
aws sts get-caller-identity
~~~

3. Đối chiếu Account và Arn với vai trò lab trên AWS Console. Nếu sai hoặc phiên hết hạn, dừng lại và đăng nhập lại. Giữ cửa sổ này cho các bước sau.

#### Lab 2 · 8 phút · Kiểm thử và đóng gói

1. Từ thư mục chứa `template.yaml`, tạo môi trường Python riêng. Đặt đường dẫn backend trong lúc chạy test.

~~~powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend/requirements.txt -r tests/requirements.txt
$env:PYTHONPATH = "backend"
python -m pytest -q
Remove-Item Env:PYTHONPATH
~~~

2. Nếu test đạt, kiểm tra template, đóng gói Lambda và cài frontend theo lockfile.

~~~powershell
sam validate --lint --region ap-southeast-1
sam build
npm.cmd ci --prefix frontend
Test-Path .aws-sam/build/template.yaml
~~~

3. Đợi `Build Succeeded` và `True`. Nếu thiếu module, kiểm tra `python -m pip --version` có trỏ đến `.venv`. Chưa có stack ứng dụng để kiểm tra trên Console ở bước này.

<!-- S01 pytest and SAM build -->

#### Tài liệu tham khảo

[AWS CLI – Caller identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) · [SAM validate](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html) · [SAM build](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-build.html)

---

[Workshop](../) · Tiếp theo → [Lab 3 · Triển khai SAM](../5.3-backend-deployment/5.3.1-sam-deployment/)
