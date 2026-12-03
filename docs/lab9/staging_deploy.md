# Lab 9 Bonus (+1.0đ) — Triển khai Phiên bản Staging

**Người thực hiện:** Đạt (`@EddieOuttaHere`) — Issue #99

---

## 1. Kiến trúc & Cấu hình Staging

Ứng dụng **FIT Study Assistant API** được chuẩn bị sẵn sàng để triển khai lên môi trường Staging công khai (PaaS **Render** thông qua Blueprint `render.yaml`, hoặc bất kỳ nền tảng hỗ trợ Docker/Python nào như Railway, Fly.io, Hugging Face Spaces).

### Tệp cấu hình triển khai (`render.yaml`)
- **Service:** `study-assistant-api-staging` (Web Service, Free Plan)
- **Build Command:** `pip install -r requirements.txt && pip install -e .`
- **Start Command:** `uvicorn assistant_api.main:create_app --factory --host 0.0.0.0 --port $PORT`
- **Health Check:** `/health` (Render tự động ping xác nhận trả về HTTP `200` `{"status":"ok","version":"1.0.0"}`)

### Bảo mật Secrets (Twelve-Factor III. Config)
- **Không** chứa bất kỳ API key hay secret thật nào trong `render.yaml` hoặc repository.
- Các biến nhạy cảm (`API_ADMIN_KEY`, `SESSION_SALT`) được Render tự động sinh ngẫu nhiên qua `generateValue: true` và tiêm vào runtime environment.
- `LLM_PROVIDER=stub` được cấu hình mặc định cho bản Staging demo offline/không tốn phí API ngoài.

---

## 2. Thông tin Truy cập Staging (Cập nhật sau khi Deploy trên Render)

| Hạng mục | Giá trị |
|---|---|
| **Nền tảng Staging** | Render (Blueprint `render.yaml`) |
| **Public Staging URL** | `[CẬP NHẬT URL SAU KHI DEPLOY: https://study-assistant-api-staging.onrender.com]` |
| **Health Endpoint** | `[CẬP NHẬT URL]/health` |
| **Swagger Docs** | `[CẬP NHẬT URL]/docs` |
| **Trạng thái kiểm tra** | Chờ kích hoạt Blueprint trên tài khoản Render |

---

## 3. Quy trình Deploy & Kiểm chứng (3 bước)

1. Đăng nhập [dashboard.render.com](https://dashboard.render.com) → chọn **New +** → **Blueprint** → chọn repo `25127029-DBDANH/assistant-core-lab-team07`.
2. Render tự đọc `render.yaml`, build dependencies và khởi chạy `uvicorn` tại cổng `$PORT`.
3. Kiểm chứng trực tuyến sau khi deploy thành công:
   ```bash
   curl -fs https://<your-staging-url>.onrender.com/health
   # Kỳ vọng: {"status":"ok","version":"1.0.0"}

   curl -fs -X POST https://<your-staging-url>.onrender.com/v1/chat \
     -H "Content-Type: application/json" \
     -d '{"message":"Where is the library?"}'
   ```
4. Chụp màn hình kết quả `/health` hoặc `/docs` và dán URL vào bảng `worksheets/deployment_evidence.md`.
