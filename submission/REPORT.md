# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Bá Quang Huy · 2A202603926 |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh deploy`) |
| Tên lab và Region | `day16-2a202603926` · `us-east-1` |
| Release, provider và model | `v1` (sau L4 quay lại `v1`) · `gemini` · `gemini-3.1-flash-lite` |
| Image digest | `sha256:6635a141e31dd4eafae3293e2e5e90d803df6685ed9b267bcc7c16a2177662c8` |

## Deploy và kiểm chứng API

Triển khai bằng AWS CLI script lên ECS Fargate / ECR / CloudWatch. Secret LLM được tạo trước bằng `./aws/lab.sh create-secret` (Secrets Manager: `day16/day16-2a202603926/llm-api-key/gemini`).

Xác nhận deploy (L4, bản `v2` rồi quay `v1`):

```text
Deployed v2 (sha256:6635a141e31dd4eafae3293e2e5e90d803df6685ed9b267bcc7c16a2177662c8). Run aws/lab.sh endpointto get the task URL.
```

```text
Deployed v1 (sha256:6635a141e31dd4eafae3293e2e5e90d803df6685ed9b267bcc7c16a2177662c8). Run aws/lab.sh endpointto get the task URL.
```

Kết quả `DAY16_SMOKE` sau `./aws/lab.sh verify` (bản `v2`):

```text
DAY16_SMOKE {"status": "ok", "version": "v2", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "8f70ad121eb94983856e17f5a9794808", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên AWS bao gồm:\n\n1.  **ECR (Elastic Container Registry):** Lưu trữ Docker image của chatbot.\n2.  **ECS (Elastic Container Service):** Quản lý và lập lịch chạy dịch vụ chatbot.\n3.  **Fargate:** Cung cấp hạ tầng tính toán (serverless) để chạy container.\n4.  **CloudWatch:** Thu thập và giám sát logs của hệ thống."}
```

Kết quả `DAY16_SMOKE` sau khi quay về `v1`:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "92e9978d475d4353bfd82da747410bee", "reply": "Dựa trên ghi chú Day 16, các bước triển khai chatbot lên cloud thường bao gồm:\n\n**Trên AWS:**\n1. **ECR (Elastic Container Registry):** Lưu trữ Docker image của chatbot.\n2. **ECS (Elastic Container Service):** Lên lịch và quản lý việc chạy service.\n3. **Fargate:** Cung cấp hạ tầng tính toán (serverless compute).\n4. **CloudWatch:** Thu thập và giám sát logs.\n\n**Trên Google Cloud (GCP):**\n1. **Artifact Registry:** Lưu trữ Docker image của chatbot.\n2. **Cloud Run:** Triển khai và chạy container (serverless).\n3. **Cloud Logging:** Thu thập và giám sát logs.\n\n*(Lưu ý: Nếu chatbot của bạn có chứa API key hoặc mật khẩu, hãy nhớ sử dụng dịch vụ quản lý bí mật (Secrets Manager) để bảo mật thay vì lưu trực tiếp trong mã nguồn.)*"}
```

## Đối chiếu log

Đã chạy `./aws/lab.sh logs` và thấy log CloudWatch từ task ECS Fargate (`ecs/chatbot/8b5b755961474172a47f2e9b981cfb6d`) trả `GET /healthz` 200 OK, xác nhận container đang chạy trên cloud.

`request_id` cần đối chiếu từ `DAY16_SMOKE`:

- `v2`: `8f70ad121eb94983856e17f5a9794808`
- `v1` (sau rollback): `92e9978d475d4353bfd82da747410bee`

> Thiếu bằng chứng: dòng `chat_ok request_id=... version=... latency_ms=... tool_calls=...` không còn trong scrollback terminal đã lưu, và log group đã bị xóa khi `destroy`. Nếu còn ảnh/chụp màn hình dòng `chat_ok` khớp một trong hai `request_id` trên, hãy dán vào đây trước khi nộp.

Mẫu dòng cần dán (nếu còn):

```text
chat_ok request_id=92e9978d475d4353bfd82da747410bee version=v1 latency_ms=... tool_calls=...
```

## Danh tính, đường request và secret

- **Deploy identity:** tài khoản AWS cá nhân (account `249853693925`), gọi AWS CLI qua profile SSO/`AWS_PROFILE` để chạy `create-secret`, `deploy`, `verify`, `logs`, `destroy`.
- **Runtime identity:** ECS task **execution role** của stack (không dùng task role cho app). Role này kéo image từ ECR repo của lab, ghi log CloudWatch của stack, và đọc đúng ARN secret LLM.
- **Secret:** key nằm trong AWS Secrets Manager (`day16/day16-2a202603926/llm-api-key/gemini`). Khi task start, ECS inject key vào biến môi trường `LLM_API_KEY` qua field Secrets của task definition.
- **Đường request:** máy học viên → public IPv4 của task Fargate (TCP 8080, giới hạn `STUDENT_CIDR` /32) → container chatbot → HTTPS ra Internet tới Gemini API. Log stdout đi CloudWatch Logs (`awslogs`).

## Dọn tài nguyên

Lệnh:

```bash
./aws/lab.sh destroy
```

Bằng chứng hoàn tất:

```text
cleanup_ok lab=day16-2a202603926
```

Xóa secret tự tạo (destroy không xóa secret):

```bash
aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"
```

```json
{
    "ARN": "arn:aws:secretsmanager:us-east-1:249853693925:secret:day16/day16-2a202603926/llm-api-key/gemini-uQjYTx",
    "Name": "day16/day16-2a202603926/llm-api-key/gemini",
    "DeletionDate": "2026-12-31T15:50:33.104000+07:00"
}
```

## Phần tự chọn hoặc lỗi còn gặp

Đã làm L4 phát hành và quay lui:

1. `./aws/lab.sh deploy v2` → `verify` → `version: v2`, `request_id=8f70ad121eb94983856e17f5a9794808`
2. `./aws/lab.sh deploy v1` → `verify` → `version: v1`, `request_id=92e9978d475d4353bfd82da747410bee`

Chuỗi quan sát được: **`v1 → v2 → v1`**.

Lưu ý vận hành: phiên AWS SSO từng hết hạn (`Token has expired and refresh failed`); đã đăng nhập lại rồi tiếp tục. Tài nguyên lab và secret đã thu hồi trước khi nộp.
