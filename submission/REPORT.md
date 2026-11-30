# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Thanh Liêm · `2A202603358` |
| Cloud và cách triển khai | Microsoft Azure · Azure CLI (`az` + Docker Buildx, Azure Container Apps, ACR, Key Vault) |
| Tên lab và Region | `day16-2a202603358` (`rg-day16-2a202603358`) · `southeastasia` |
| Release, provider và model | `v1` · `openai` (DeepInfra OpenAI-compatible endpoint) · `deepseek-ai/DeepSeek-V4.1-Flash-1017` |
| Image digest | `sha256:e066407fea51b0718b9a3ad402097ccf4321cb71d1f64655541c1d857a99e3d8` |

## Deploy và kiểm chứng API

- **Xác nhận deploy (`az containerapp create`):**
  ```json
  {
    "fqdn": "app-day16-2a202603358.yellowdune-64a9066a.southeastasia.azurecontainerapps.io",
    "latestRevision": "app-day16-2a202603358--ia7310i",
    "name": "app-day16-2a202603358",
    "provisioningState": "Succeeded",
    "runningStatus": "Running"
  }
  ```
- **Image reference:** `acrday162a202603358.azurecr.io/chatbot@sha256:e066407fea51b0718b9a3ad402097ccf4321cb71d1f64655541c1d857a99e3d8`
- **Kiểm tra endpoint:**
  - `GET /healthz` → `{"status":"ok"}`
  - `GET /version` → `{"version":"v1","provider":"openai","model":"deepseek-ai/DeepSeek-V4.1-Flash-1017"}`
- **Kết quả `DAY16_SMOKE` (`python app/smoke.py`):**
  ```text
  DAY16_SMOKE {"status": "ok", "version": "v1", "model": "deepseek-ai/DeepSeek-V4.1-Flash-1017", "provider": "openai", "request_id": "6c466e0868124f1196a94a313732a97c", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên cloud:\n\n**AWS**\n1. Đóng gói chatbot thành Docker image và đẩy lên **ECR** (nơi lưu image).\n2. Dùng **ECS** để điều phối/schedule service.\n3. **Fargate** cung cấp compute (không cần quản lý server).\n4. **CloudWatch** nhận log.\n\n**Google Cloud**\n1. Đẩy image lên **Artifact Registry**.\n2. **Cloud Run** chạy container (serve).\n3. **Cloud Logging** nhận log.\n\nBạn muốn mình đi sâu vào phần secrets (cấu hình API key cho chatbot) không?"}
  ```

### Ảnh chụp minh họa trên Azure Portal

![Tổng quan Resource Group rg-day16-2a202603358](images/Resource-Group.png)

![Container App app-day16-2a202603358 đang Running](images/Container-App.png)

## Đối chiếu log

- **Nguồn log:** Azure Container Apps Console Logs & Azure Log Analytics (`ContainerAppConsoleLogs_CL`, revision `app-day16-2a202603358--ia7310i`, `TimeGenerated: 2026-11-30T10:29:03.4915906Z`).
- **Dòng `chat_ok` khớp `request_id`:**
  ```text
  INFO:     chat_ok request_id=6c466e0868124f1196a94a313732a97c version=v1 latency_ms=3225 tool_calls=2
  ```
- **Đối chiếu:** `request_id` (`6c466e0868124f1196a94a313732a97c`) khớp chính xác với phản hồi `DAY16_SMOKE`, `version=v1`, `latency_ms=3225`, `tool_calls=2`.

## Danh tính, đường request và secret

- **Danh tính deploy:** Tài khoản Microsoft Entra ID của học viên (qua `az login`), có quyền trên Resource Group `rg-day16-2a202603358` và vai trò `Key Vault Secrets Officer` trên Key Vault `kv-day16-2a202603358` để đẩy image lên ACR, lưu secret và triển khai Container App.
- **Danh tính runtime:** User-Assigned Managed Identity `id-day16-2a202603358` gắn vào Container App, chỉ được cấp quyền tối thiểu: `AcrPull` (trên ACR `acrday162a202603358`) và `Key Vault Secrets User` (trên Key Vault `kv-day16-2a202603358`).
- **Đường đi request:** Client gọi HTTPS tới ingress công khai của Azure Container Apps (`https://app-day16-2a202603358.yellowdune-64a9066a.southeastasia.azurecontainerapps.io:443`) → Envoy ingress proxy chuyển tiếp HTTP vào container tại cổng `8080` → container gọi outbound HTTPS tới DeepInfra API (`https://api.deepinfra.com/v1/openai`).
- **Cách runtime nhận key:** Key API LLM (`llm-api-key`) do học viên tự tạo và lưu trong Azure Key Vault `kv-day16-2a202603358`. Khi khởi động revision, Azure Container Apps sử dụng Managed Identity `id-day16-2a202603358` để đọc secret qua `keyvaultref` và truyền vào biến môi trường `LLM_API_KEY` của container (không lưu key trong Docker image hay log).

## Dọn tài nguyên

- **Tên lab & Resource Group đã thu hồi:** `day16-2a202603358` (`rg-day16-2a202603358`)
- **Lệnh đã chạy:**
  ```powershell
  az group delete --name rg-day16-2a202603358 --yes
  az group exists --name rg-day16-2a202603358
  az keyvault purge --name kv-day16-2a202603358 --location southeastasia
  ```
- **Kết quả xác nhận:**
  ```text
  rg_exists=false
  deleted_kv=kv-day16-2a202603358
  remaining_kv_after_purge=
  cleanup_ok lab=day16-2a202603358
  ```
  Toàn bộ tài nguyên (Container App, Container Apps Environment, Log Analytics Workspace, ACR, Managed Identity và Key Vault — kể cả bản soft-deleted) đã được thu hồi hoàn toàn.

## Phần tự chọn hoặc lỗi còn gặp

- **L4 · Thử phát hành `v2` và quay lui về `v1`:**
  - **Phát hành `v2`:** Đẩy tag `chatbot:v2` lên ACR và cập nhật Container App (`revision: app-day16-2a202603358--0000003`, `Succeeded`). Sau khi traffic chuyển 100%, `GET /version` trả về `{"version":"v2","provider":"openai","model":"deepseek-ai/DeepSeek-V4.1-Flash-1017"}` và `DAY16_SMOKE` đạt với `request_id=d605ee4b4e994f02a1d8d5b96391a110`.
  - **Quay lui `v1`:** Cập nhật lại về image digest `v1` với `APP_VERSION=v1` (`revision: app-day16-2a202603358--0000004`, `Succeeded`, `TrafficWeight=100`). `GET /version` trả về `{"version":"v1","provider":"openai","model":"deepseek-ai/DeepSeek-V4.1-Flash-1017"}` và `DAY16_SMOKE` đạt với `request_id=02d214b5fe1349e1a4894034f8c99bf6`.
- **Lỗi đã gặp & khắc phục trong quá trình làm:** Khi tạo Container Apps Environment mặc định bằng `containerapp` extension `1.3.0b6`, Azure dùng chế độ Express nên báo `ExpressKeyVaultSecretsNotSupported` khi tham chiếu `keyvaultref`. Đã khắc phục bằng cách tạo lại Environment với `--environment-mode WorkloadProfiles`.
