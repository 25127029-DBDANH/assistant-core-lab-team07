# Lab 9 — Part D: Docker Compose & Volume Persistence Verification (Issue #96)

## 1. Cấu hình `compose.yaml` (Task C3)

Đã bổ sung service `ui` vào `compose.yaml` để kết nối đồng thời Backend API (`api`) và Streamlit UI (`ui`) trong cùng Docker Compose network:

- **Service `api`**:
  - `build: .`, `image: study-assistant-api:0.9`
  - `env_file: .env` (không đóng gói secret vào image)
  - `environment`: `DATABASE_URL: sqlite:////data/assistant.db`
  - `ports`: `8000:8000`
  - `volumes`: `assistant-data:/data` (named volume giữ dữ liệu SQLite bền vững qua restart)
  - `healthcheck`: gọi `http://127.0.0.1:8000/health` mỗi `10s`, timeout `3s`, retries `5`
- **Service `ui`** (Task C3):
  - `build`: `context: .`, `dockerfile: Dockerfile.ui`
  - `image: study-assistant-ui:0.9`
  - `environment`: `ASSISTANT_API_URL: http://api:8000` (dùng tên service `api` trong Compose network thay vì `localhost`)
  - `ports`: `8501:8501`
  - `depends_on`: `api` với `condition: service_healthy`

## 2. Kiểm tra cấu trúc Compose & Tự động hóa (`check_lab9.py`)

### 2.1. Kiểm tra cú pháp YAML bằng Docker Compose CLI
```bash
docker compose config --quiet && echo "compose.yaml valid"
# Output: compose.yaml valid
```

### 2.2. Chạy `python scripts/check_lab9.py`

**Trên nhánh `feat/issue-88-c3-docker-compose-volume` (độc lập với Issue #95):**
```text
[ OK ] Dockerfile exists
[ OK ] starts FROM a slim Python image
[FAIL] copies requirements.txt BEFORE the code (layer cache)
        -> move COPY requirements.txt + RUN pip install above COPY src/
[FAIL] installs dependencies without cache
[ OK ] does not run as root
[FAIL] server listens on 0.0.0.0:8000
        -> CMD [..., "--host", "0.0.0.0", "--port", "8000"]
[ OK ] no secret in the Dockerfile
[ OK ] .dockerignore excludes .env
[ OK ] .dockerignore excludes .venv
[ OK ] .dockerignore excludes *.db
[ OK ] compose has an 'api' service
[ OK ] compose has a 'ui' service
[ OK ] ui talks to http://api:8000
[ OK ] api reads secrets from .env
[ OK ] database on a named volume
[ OK ] CI runs on pull requests
[ OK ] CI runs ruff
[ OK ] CI runs pytest
[ OK ] CI builds the Docker image

16 OK, 3 to fix
```
*(Toàn bộ 5/5 tiêu chí của `compose.yaml` đều đạt `[ OK ]`; 3 mục `[FAIL]` còn lại thuộc `Dockerfile` của Issue #95).*

**Khi kết hợp với `Dockerfile` từ Issue #95 (`origin/feat/issue-95-c1-c2-assistant-dockerfile`):**
```text
19 OK, 0 to fix
```

## 3. Quy trình kiểm chứng chạy hệ thống (D.3) & Volume Persistence (D.4)

### 3.1. Các bước thực thi
```bash
# 1. Tạo .env từ .env.example (không commit .env)
cp .env.example .env

# 2. Build và khởi chạy đồng thời api + ui
docker compose up -d --build
docker compose ps
# Kỳ vọng: service `api` ở trạng thái `healthy` và service `ui` đang chạy ở cổng 8501.

# 3. Gửi câu hỏi quy chế qua UI (http://localhost:8501) hoặc API và lưu feedback 👍
#    (SQLite ghi vào /data/assistant.db nằm trên named volume `assistant-data`)

# 4. Xóa container (KHÔNG dùng cờ -v để giữ lại volume) và khởi chạy lại
docker compose down
docker compose up -d

# 5. Gọi endpoint admin GET /v1/feedback kèm header X-API-Key để xác nhận dữ liệu còn nguyên vẹn
curl -fs http://localhost:8000/v1/feedback -H "X-API-Key: change-me"
```

### 3.2. Ghi chú môi trường local
- Khi chạy `docker compose up -d --build` trên máy local, Docker Desktop gặp lỗi chứng chỉ TLS khi pull base image từ Docker Hub:
  `failed to fetch anonymous token: Get "https://auth.docker.io/token...": tls: failed to verify certificate: x509: "auth.docker.io" certificate is not trusted`.
- Việc build cả hai image `Dockerfile` và `Dockerfile.ui` được kiểm chứng trực tiếp qua workflow CI GitHub Actions (`docker` job trong `.github/workflows/ci.yml`).
