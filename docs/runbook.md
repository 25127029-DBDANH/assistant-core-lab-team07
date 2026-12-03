# Runbook — Study Assistant

Sổ tay vận hành chính thức cho hệ thống **FIT Study Assistant** (`assistant-api` + `ui`).

---

## 1. Start (local, with Docker)
```bash
cp .env.example .env          # cập nhật giá trị cấu hình; KHÔNG BAO GIỜ commit .env
docker compose up --build     # UI: http://localhost:8501 | API Docs: http://localhost:8000/docs
docker compose logs -f api    # theo dõi logs realtime của API
docker compose logs -f ui     # theo dõi logs realtime của Streamlit UI
docker compose down           # dừng container (volume assistant-data vẫn được giữ nguyên)
```

---

## 2. Start (without Docker)
```bash
pip install -r requirements.txt && pip install -e .
uvicorn assistant_api.main:create_app --factory       # Terminal 1 (API tại http://127.0.0.1:8000)
streamlit run ui/app.py                               # Terminal 2 (UI tại http://localhost:8501)
```

---

## 3. Health & Verification
| Check | Command | Healthy Output |
|---|---|---|
| API alive | `curl -fs http://localhost:8000/health` | `{"status":"ok","version":"1.0.0"}` |
| Chat smoke test | `curl -fs -X POST http://localhost:8000/v1/chat -H "Content-Type: application/json" -d '{"message":"hi"}'` | JSON có `answer`, `intent`, `request_id` |
| Containers | `docker compose ps` | `api` ở trạng thái `healthy`, `ui` ở trạng thái `running` |
| Lab 9 self-check | `python scripts/check_lab9.py` | Tất cả mục `[ OK ]` |

---

## 4. Common Problems & Troubleshooting
| Symptom | Likely Cause | Action |
|---|---|---|
| UI báo backend not reachable | Container `api` chưa `healthy`, hoặc sai `ASSISTANT_API_URL` | Chạy `docker compose ps`, `docker compose logs api`; kiểm tra `ASSISTANT_API_URL=http://api:8000` (tên service trong Compose network, không dùng `localhost`) |
| Mọi câu trả lời đều ra `"I don't know"` | Thư mục `data/kb/` chưa được copy vào image | Kiểm tra `COPY data/ data/` trong `Dockerfile` và build lại bằng `docker compose up --build` |
| HTTP `500` trên `POST /v1/chat` | Sai giá trị trong `.env` hoặc lỗi quyền ghi volume `/data` | Chạy `docker compose logs api`, đối chiếu `.env` với `.env.example`, kiểm tra quyền thư mục `/data` của user `appuser` |
| Dữ liệu mất sau khi `down` | Chạy nhầm `docker compose down -v` | Không dùng cờ `-v` khi restart bình thường để bảo toàn named volume `assistant-data` |

---

## 5. Release and Rollback
1. **Merge:** Chỉ merge vào `main` khi toàn bộ CI (`test` + `docker` jobs trong `.github/workflows/ci.yml`) đều xanh.
2. **Tag release:**
   ```bash
   git tag -a v0.9 -m "Lab 9 release"
   git push origin v0.9
   ```
3. **Build & tag images:**
   ```bash
   docker build -t study-assistant-api:0.9 .
   docker build -f Dockerfile.ui -t study-assistant-ui:0.9 .
   ```
4. **Rollback khi phát hiện lỗi sau phát hành:**
   - **Cách 1 (Nhanh nhất — Docker image tag):** Cập nhật `image: study-assistant-api:0.8` trong `compose.yaml` (hoặc chạy trực tiếp `docker run -d -p 8000:8000 --env-file .env study-assistant-api:0.8`) để khôi phục bản ổn định trước đó.
   - **Cách 2 (Mã nguồn — Git):** Chạy `git revert <bad_commit_sha>` và push lên `main` để CI tự động kiểm thử và build lại image sạch.

---

## 6. Secrets Management
- File `.env` chỉ tồn tại trên máy chạy dịch vụ (local/staging/prod); sử dụng **GitHub Actions Secrets** cho CI/CD.
- `.dockerignore` phải loại trừ `.env`, `.venv`, `*.db` để không vô tình đóng gói dữ liệu nhạy cảm vào Docker image.
- Không bao giờ lưu API key, salt, mật khẩu vào trong image, repository, logs hay ảnh chụp màn hình.
