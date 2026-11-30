# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Vũ Đình Thắng · 2A202603753 |
| Cloud và cách triển khai | AWS · Terraform (`./aws/lab.sh deploy-tf` / `destroy-tf`) |
| Tên lab và Region | `day16-2a202603753-tf` · `us-east-1` |
| Release, provider và model | `v1` · `gemini` · `gemini-3.1-flash-lite` |
| Image digest | `sha256:a1ae4ec72e9943f8d1eb5d0ce833f204890e798cab244e6b7f4611fda0663e76` |

Account ID được che (`<ACCOUNT>`) trong toàn bộ báo cáo và ảnh chụp.

## Deploy và kiểm chứng API

Secret chứa key LLM được tự tạo trước khi deploy:

```text
$ export AWS_LLM_SECRET_ARN="$(./aws/lab.sh create-secret)"
arn:aws:secretsmanager:us-east-1:<ACCOUNT>:secret:day16/day16-2a202603753-tf/llm-api-key/gemini-46eTb4
```

Kết quả `./aws/lab.sh deploy-tf v1`:

```text
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.

Outputs:

ecs_cluster = "day16-2a202603753-tf"
log_group = "/ecs/day16-2a202603753-tf"
repository_url = "<ACCOUNT>.dkr.ecr.us-east-1.amazonaws.com/day16-2a202603753-tf"
task_definition = "arn:aws:ecs:us-east-1:<ACCOUNT>:task-definition/day16-2a202603753-tf:1"
Deployed v1 (sha256:a1ae4ec72e9943f8d1eb5d0ce833f204890e798cab244e6b7f4611fda0663e76). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả `./aws/lab.sh verify` (health `/healthz` và `/version` đạt, `/chat` trả lời thật):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "44323e8e674a473881915d250c1fa770", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên AWS bao gồm:\n\n1.  **Lưu trữ:** Đẩy image của chatbot lên **Amazon ECR**.\n2.  **Lập lịch:** Sử dụng **Amazon ECS** để quản lý và lập lịch chạy dịch vụ.\n3.  **Tính toán:** Sử dụng **AWS Fargate** để cung cấp môi trường chạy mà không cần quản lý máy chủ.\n4.  **Giám sát:** Cấu hình **Amazon CloudWatch** để thu thập và theo dõi nhật ký (logs) của chatbot."}
```

### Bằng chứng dịch vụ chạy trên cloud

ECS service `chatbot` trong cluster `day16-2a202603753-tf`: Status **Active**, **1 running / 0 pending**, Deployment status **Success**.

![ECS service chatbot - Health and metrics](images/ecs-service-health.png)

Tab Deployments: task definition `day16-2a202603753-tf:3` (lần deploy thứ ba, tức rollback về `v1` trong phần L4), timeline hoàn tất, circuit breaker 0/3 failed tasks.

![ECS service chatbot - Deployments](images/ecs-service-deployments.png)

ECR repository `day16-2a202603753-tf`: một image mang tag `v1, v2` với digest `sha256:a1ae4ec72e99…`, khớp dòng `Deployed`.

![ECR images](images/ecr-images.png)

## Đối chiếu log

Kết quả `./aws/lab.sh logs` trên CloudWatch Logs (`/ecs/day16-2a202603753-tf`), dòng khớp `request_id` của lượt verify ở trên:

```text
2026-11-30T16:47:21.980000+00:00 ecs/chatbot/2d31ee046a754b0e922f9611aab9c9a7 INFO:     chat_ok request_id=44323e8e674a473881915d250c1fa770 version=v1 latency_ms=7245 tool_calls=1
```

| Trường | Response (`DAY16_SMOKE`) | Log (`chat_ok`) |
| --- | --- | --- |
| `request_id` | `44323e8e674a473881915d250c1fa770` | `44323e8e674a473881915d250c1fa770` ✔ |
| Release | `v1` | `version=v1` ✔ |
| `tool_calls` | — | `1` |
| `latency_ms` | — | `7245` |

## Danh tính, đường request và secret

**Danh tính deploy.** IAM user `day16-2A202603753` trong AWS account cá nhân, gắn `AdministratorAccess`, đăng nhập AWS CLI bằng access key qua profile `day16`. Danh tính này chạy `lab.sh`/Terraform để tạo VPC, security group, ECR, ECS, IAM role và CloudWatch log group, push image lên ECR và tạo secret. Nó không được dùng bên trong container.

**Danh tính runtime.** ECS task execution role do Terraform tạo (`aws_iam_role.execution`, trust `ecs-tasks.amazonaws.com`). Role chỉ có quyền tối thiểu:
- `ecr:GetAuthorizationToken` và kéo image từ đúng repository của lab;
- `logs:CreateLogStream`, `logs:PutLogEvents` vào log group của lab;
- `secretsmanager:GetSecretValue` trên **đúng ARN secret** tôi đã tạo (cùng `kms:Decrypt` qua Secrets Manager).

Task definition không gắn task role, nên code trong container không có quyền gọi AWS API. Như vậy người tạo hạ tầng có quyền rộng, còn thứ chạy ứng dụng chỉ có quyền tối thiểu.

**Secret và cách runtime nhận key.** Key Gemini chỉ nằm trong `.env` trên máy cá nhân. `./aws/lab.sh create-secret` đưa key vào AWS Secrets Manager (`day16/day16-2a202603753-tf/llm-api-key/gemini`). Terraform chỉ lưu ARN của secret, không lưu giá trị. Task definition khai báo `secrets = [{ name = "LLM_API_KEY", valueFrom = <secret ARN> }]`. Khi khởi động task, ECS agent dùng execution role đọc secret và inject thành biến môi trường `LLM_API_KEY` trong container. Key không nằm trong image, code, task definition dạng plaintext hay Terraform state.

**Đường request.**

```text
Máy học viên (IPv4 công cộng /32)
  └─HTTP :8080─► Security group (ingress chỉ cho STUDENT_CIDR = IP của tôi /32, cổng 8080)
                   └─► Public IP của task Fargate (subnet public, VPC 10.16.0.0/16, Internet Gateway)
                         └─► Container chatbot (uvicorn :8080: /healthz, /version, /chat)
                               └─HTTPS :443 (egress duy nhất được mở)─► Gemini API
                                     └─ log chat_ok ─► CloudWatch Logs /ecs/day16-2a202603753-tf
```

## Dọn tài nguyên

Bằng chứng (gồm cả kết quả L4) đã được lưu trước khi dọn. Dọn bằng lệnh đúng nhánh AWS Terraform, cùng checkout, `.states/`, account, Region `us-east-1` và `LAB_NAME=day16-2a202603753-tf`.

```text
$ ./aws/lab.sh destroy-tf
...
aws_internet_gateway.lab: Destruction complete after 1s
aws_vpc.lab: Destroying... [id=vpc-035e37fe525aca34f]
aws_vpc.lab: Destruction complete after 1s

Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-2a202603753-tf
```

Xóa secret tự tạo (Secrets Manager lên lịch xóa hẳn sau 30 ngày):

```text
$ aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"
{
    "ARN": "arn:aws:secretsmanager:us-east-1:<ACCOUNT>:secret:day16/day16-2a202603753-tf/llm-api-key/gemini-46eTb4",
    "Name": "day16/day16-2a202603753-tf/llm-api-key/gemini",
    "DeletionDate": "2026-12-31T01:36:28.263000+07:00"
}
```

Kiểm tra lại sau khi dọn:

| Tài nguyên | Kết quả |
| --- | --- |
| ECS cluster `day16-2a202603753-tf` | `INACTIVE`, 0 service |
| ECR repository `day16-2a202603753-tf` | `RepositoryNotFoundException` |
| CloudWatch log group `/ecs/day16-2a202603753-tf` | 0 log group |
| VPC `10.16.0.0/16` | 0 VPC |
| Secret `day16/day16-2a202603753-tf/llm-api-key/gemini` | Đã lên lịch xóa (`DeletionDate` ở trên) |

Sau lab, access key của IAM user `day16-2A202603753` được deactivate và xóa trong IAM Console.

## Phần tự chọn hoặc lỗi còn gặp

### L4 · Phát hành và quay lui `v1 → v2 → v1`

| Bước | Lệnh | Digest | Task definition | `DAY16_SMOKE` | `chat_ok` |
| --- | --- | --- | --- | --- | --- |
| Ban đầu | `deploy-tf v1` | `sha256:a1ae4ec7…0663e76` | `:1` | `version=v1`, `request_id=44323e8e674a473881915d250c1fa770` | `version=v1 latency_ms=7245 tool_calls=1` |
| Phát hành | `deploy-tf v2` | `sha256:a1ae4ec7…0663e76` | `:2` | `version=v2`, `request_id=644c877a50d1445eaac378bad197ca7c` | `version=v2 latency_ms=2799 tool_calls=2` |
| Quay lui | `deploy-tf v1` | `sha256:a1ae4ec7…0663e76` | `:3` | `version=v1`, `request_id=acb92691328d425bb512b09cea9c2dd7` | `version=v1 latency_ms=12724 tool_calls=1` |

```text
2026-11-30T17:32:33.817000+00:00 ecs/chatbot/be4068b6fd1b4991a993494bcf69972d INFO:     chat_ok request_id=644c877a50d1445eaac378bad197ca7c version=v2 latency_ms=2799 tool_calls=2
2026-11-30T17:35:12.279000+00:00 ecs/chatbot/baab5fb9d55b4a968a4f1b7b7b906030 INFO:     chat_ok request_id=acb92691328d425bb512b09cea9c2dd7 version=v1 latency_ms=12724 tool_calls=1
```

Nhận xét: `v1` và `v2` build từ cùng mã nguồn nên image giống hệt nhau, cùng một digest (ECR hiển thị một image mang hai tag `v1, v2`). Release được phân biệt qua biến môi trường do task definition truyền vào, thể hiện ở `/version` và trường `version` trong log. Rollback về `v1` dùng lại đúng digest đã kiểm chứng, không build lại. ECR dùng tag bất biến nên tag `v1` không thể bị ghi đè.

### Lỗi đã gặp và cách xử lý

1. **`create-secret` lỗi trên Windows (Git Bash).** `aws.exe` không đọc được file tạm `/tmp/tmp.XXXX` do `mktemp` tạo: `Unable to load paramfile file:///tmp/...`. Cách xử lý: đặt `TMPDIR` sang một thư mục dạng đường dẫn Windows (`C:/...`), không sửa mã nguồn. File tạm chứa key vẫn được script xóa sau khi tạo secret.
2. **`verify` trả `API verification failed (502)`.** Log ghi `chat_failed ... error_type=GoogleAPIError`. Gọi trực tiếp Gemini API bằng cùng key thì nhận `503 UNAVAILABLE: This model is currently experiencing high demand`, xen kẽ với 200 OK. Key và hạ tầng AWS đều đúng (`/healthz`, `/version` đạt). Thử lại sau vài phút thì đạt `status: ok`. Ở phần L4, lượt verify `v2` thất bại 6 lần liên tiếp vì lý do tương tự trước khi thành công.
3. **`smoke.py` lỗi `UnicodeEncodeError` khi in câu trả lời tiếng Việt** trên console Windows (cp1252). Request đã thành công phía server. Cách xử lý: chạy với `PYTHONUTF8=1`.
