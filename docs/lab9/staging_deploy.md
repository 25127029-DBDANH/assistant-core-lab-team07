# Lab 9 Bonus (+1.0đ) — Triển khai Phiên bản Staging

**Người thực hiện:** Đạt (`@EddieOuttaHere`) — Issue #99

---

## 1. Thông tin Truy cập Staging (Đã triển khai & Kiểm chứng Live)

| Hạng mục | Giá trị |
|---|---|
| **Nền tảng Staging** | Render (Blueprint `render.yaml`) |
| **Public Staging URL** | https://study-assistant-api-staging.onrender.com |
| **Health Endpoint** | https://study-assistant-api-staging.onrender.com/health |
| **Swagger Docs** | https://study-assistant-api-staging.onrender.com/docs |
| **Trạng thái Deploy** | **Live** (Build & Deploy thành công trong 1m 14s) |

---

## 2. Kiến trúc & Cấu hình Staging (`render.yaml`)

- **Service:** `study-assistant-api-staging` (Web Service, Free Plan)
- **Build Command:** `pip install -r requirements.txt && pip install -e .`
- **Start Command:** `uvicorn assistant_api.main:create_app --factory --host 0.0.0.0 --port $PORT`
- **Health Check:** `/health` (Render tự động ping xác nhận HTTP `200` `{"status":"ok","version":"1.0.0"}`)

### Bảo mật Secrets (Twelve-Factor III. Config)
- **Không** chứa bất kỳ API key hay secret thật nào trong `render.yaml` hoặc repository.
- Các biến nhạy cảm (`API_ADMIN_KEY`, `SESSION_SALT`) được Render tự động sinh ngẫu nhiên qua `generateValue: true` và tiêm vào runtime environment.
- `LLM_PROVIDER=stub` được cấu hình mặc định cho bản Staging demo offline/không tốn phí API ngoài.

---

## 3. Kết quả Kiểm chứng Trực tuyến (Live Verification)

### Kiểm tra `/health`
```bash
curl -fs https://study-assistant-api-staging.onrender.com/health
```
Kết quả thực tế:
```json
{"status":"ok","version":"1.0.0"}
```

### Kiểm tra `POST /v1/chat`
```bash
curl -fs -X POST https://study-assistant-api-staging.onrender.com/v1/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"Where is the library?"}'
```
Kết quả thực tế:
```json
{"answer":"Library: room B.201, open Mon-Sat 07:00-20:00.","intent":"office","sources":[],"degraded":false,"escalate":false,"path":"deterministic","confidence":null,"request_id":"597537e96f6a"}
```

---

## 4. Ảnh chụp Màn hình Minh chứng

### Trạng thái Deploy Live trên Render Dashboard
![Render Deploy Live](screenshots/staging_render_live.png)

### Kết quả `/health` trên Public Staging URL
![Staging Health Check](screenshots/staging_health.png)
