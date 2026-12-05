# Bằng chứng thực hành Lab 9 — Part B (D1–D4): Container `hello-docker` & Layer Caching

- **Issue:** #94
- **Người thực hiện:** Khang (`@ankhang-maker`)
- **Môi trường kiểm thử:** Docker Desktop `29.9.3` (Linux container engine `desktop-linux`)

---

## 1. Hoàn thiện `practice/hello-docker/Dockerfile` (D1–D4)

Đã hoàn thiện 4 mục TODO (`D1`–`D4`) trong `practice/hello-docker/Dockerfile`:

```dockerfile
# D1: start from an official, small Python image
FROM python:3.12-slim

WORKDIR /app

# D2: copy the dependency list and install it (this layer is cached until requirements.txt changes)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# D3: copy the code
COPY hello_api.py .

EXPOSE 8000
# D4: start the server; 0.0.0.0 means "accept connections from outside the container"
CMD ["uvicorn", "hello_api:app", "--host", "0.0.0.0", "--port", "8000"]
```

> **Lưu ý về `--host 0.0.0.0`:** Uvicorn cần lắng nghe trên tất cả network interface (`0.0.0.0`) bên trong container để port mapping `-p 8000:8000` chuyển tiếp được request từ host (trình duyệt / `curl`) vào container. Nếu để `127.0.0.1`, kết nối từ bên ngoài container sẽ bị từ chối.

---

## 2. Build & Chạy Container `hello-api:1.0` (Mục B.2)

### Lệnh build và chạy

```bash
cd practice/hello-docker
docker build -t hello-api:1.0 .
docker run --rm -p 8000:8000 hello-api:1.0
```

### Tóm tắt output build lần đầu (`hello-api:1.0`)

```text
#6 [1/5] FROM docker.io/library/python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016
#6 DONE 4.9s
#7 [2/5] WORKDIR /app
#7 DONE 0.2s
#8 [3/5] COPY requirements.txt .
#8 DONE 0.0s
#9 [4/5] RUN pip install --no-cache-dir -r requirements.txt
#9 ... Successfully installed annotated-types-0.8.0 anyio-4.16.0 click-8.5.1 fastapi-0.115.0 h11-0.16.0 idna-3.20 pydantic-2.14.4 pydantic-core-2.50.5 starlette-0.38.6 typing-extensions-4.16.0 typing-inspection-0.4.5 uvicorn-0.30.6
#9 DONE 5.7s
#10 [5/5] COPY hello_api.py .
#10 DONE 0.0s
#11 naming to docker.io/library/hello-api:1.0 done
```

### Kiểm tra API & Log Container

```text
INFO:     Started server process [1]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
INFO:     172.17.0.1:33274 - "GET /hello/Lan HTTP/1.1" 200 OK
INFO:     172.17.0.1:39882 - "GET /docs HTTP/1.1" 200 OK
INFO:     172.17.0.1:39906 - "GET /openapi.json HTTP/1.1" 200 OK
```

### Ảnh chụp màn hình kiểm chứng (`hello-api:1.0`)

- `GET http://localhost:8000/hello/Lan`:

  ![Hello Lan response](screenshots/hello_lan.png)

- `GET http://localhost:8000/docs` (Swagger UI):

  ![Swagger Docs UI](screenshots/swagger_docs.png)

---

## 3. Thực hành 4 Mini-exercises (Mục B.3 & B.4)

### Bài 1 — Chạy song song 2 container ở 2 cổng khác nhau (`8000` và `8001`)

```bash
docker run -d --rm --name hello-api-8000 -p 8000:8000 hello-api:1.0
docker run -d --rm --name hello-api-8001 -p 8001:8000 hello-api:1.0
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
```

Output kiểm chứng:

```text
NAMES            IMAGE           STATUS         PORTS
hello-api-8001   hello-api:1.0   Up 3 seconds   0.0.0.0:8001->8000/tcp, [::]:8001->8000/tcp
hello-api-8000   hello-api:1.0   Up 3 seconds   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
---8000---
{"message":"Hello, Lan!"}
---8001---
{"message":"Hello, Khang!"}
```

> Cả 2 container chạy cô lập trên cùng một image `hello-api:1.0`, đều lắng nghe cổng `8000` bên trong nhưng được ánh xạ ra 2 cổng khác nhau (`8000` và `8001`) trên máy host nên không xung đột.

---

### Bài 2 — Thay đổi lời chào trong `hello_api.py` & rebuild tag `hello-api:1.1`

Đã cập nhật endpoint `/hello/{name}` trong `practice/hello-docker/hello_api.py` từ `"Hello, {name}!"` sang `"Hello from Docker, {name}!"`, sau đó build và chạy `hello-api:1.1`:

```bash
docker build --progress=plain -t hello-api:1.1 .
docker run -d --rm --name hello-v11 -p 8000:8000 hello-api:1.1
curl -s http://localhost:8000/hello/Lan
```

Output build & kiểm chứng:

```text
#5 [1/5] FROM docker.io/library/python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016
#5 DONE 0.0s
#6 [3/5] COPY requirements.txt .
#6 CACHED
#7 [2/5] WORKDIR /app
#7 CACHED
#8 [4/5] RUN pip install --no-cache-dir -r requirements.txt
#8 CACHED
#9 [5/5] COPY hello_api.py .
#9 DONE 0.0s
#10 naming to docker.io/library/hello-api:1.1 done

=== TEST hello-api:1.1 ===
{"message":"Hello from Docker, Lan!"}
```

- Ảnh chụp kiểm chứng `hello-api:1.1` tại `http://localhost:8000/hello/Lan`:

  ![Hello v1.1 response](screenshots/hello_v1_1.png)

> Vì `COPY requirements.txt .` và `RUN pip install ...` đặt trước `COPY hello_api.py .`, các layer `[1/5]`–`[4/5]` đều giữ trạng thái `CACHED`, không phải tải lại thư viện từ PyPI; chỉ có `[5/5] COPY hello_api.py .` chạy lại (`DONE 0.0s`).

---

### Bài 3 — Rebuild lại không thay đổi tệp nào để quan sát `CACHED`

Chạy lại `docker build --progress=plain -t hello-api:1.1 .` ngay sau Bài 2 mà không chỉnh sửa bất kỳ file nào:

```text
#5 [1/5] FROM docker.io/library/python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016
#5 DONE 0.0s
#6 [2/5] WORKDIR /app
#6 CACHED
#7 [4/5] RUN pip install --no-cache-dir -r requirements.txt
#7 CACHED
#8 [3/5] COPY requirements.txt .
#8 CACHED
#9 [5/5] COPY hello_api.py .
#9 CACHED
#10 naming to docker.io/library/hello-api:1.1 done
#10 DONE 0.1s
```

> Toàn bộ các layer `[1/5]`–`[5/5]` đều khớp cache (`CACHED`), Docker chỉ mất ~0.1s để xuất manifest mà không thực thi lại bước nào.

---

### Bài 4 — Thêm 1 dòng comment vào `requirements.txt`, rebuild & giải thích cơ chế Layer Caching

Đã tạm thêm 1 dòng `# cache test comment` vào `practice/hello-docker/requirements.txt` (sau khi kiểm chứng đã khôi phục lại file gốc), rồi chạy `docker build --progress=plain -t hello-api:1.2 .`:

```text
#5 [1/5] FROM docker.io/library/python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016
#5 DONE 0.0s
#6 [2/5] WORKDIR /app
#6 CACHED
#7 [3/5] COPY requirements.txt .
#7 DONE 0.0s
#8 [4/5] RUN pip install --no-cache-dir -r requirements.txt
#8 ... Successfully installed annotated-types-0.8.0 anyio-4.16.0 click-8.5.1 fastapi-0.115.0 h11-0.16.0 idna-3.20 pydantic-2.14.4 pydantic-core-2.50.5 starlette-0.38.6 typing-extensions-4.16.0 typing-inspection-0.4.5 uvicorn-0.30.6
#8 DONE 4.7s
#9 [5/5] COPY hello_api.py .
#9 DONE 0.0s
#10 naming to docker.io/library/hello-api:1.2 done
```

#### Giải thích các bước bị chạy lại theo cơ chế Layer Caching:
1. **`[1/5] FROM` và `[2/5] WORKDIR /app` vẫn giữ `CACHED`:** Vì các chỉ thị này nằm phía trên và không bị ảnh hưởng bởi nội dung `requirements.txt`.
2. **`[3/5] COPY requirements.txt .` chạy lại (`DONE 0.0s`):** Docker kiểm tra checksum (hash nội dung) của tệp được `COPY`. Dù chỉ thêm 1 dòng comment không thay đổi gói cài đặt, nội dung file đã khác trước nên cache tại layer `[3/5]` bị mất hiệu lực (*cache invalidation*).
3. **`[4/5] RUN pip install --no-cache-dir -r requirements.txt` bị chạy lại (`DONE 4.7s`):** Trong Docker, các layer được xếp chồng theo thứ tự tuần tự; một khi layer cha (`[3/5]`) thay đổi, **tất cả các layer đứng sau nó đều tự động bị vô hiệu hóa cache** và phải chạy lại từ đầu — dẫn đến việc `pip` tải và cài lại toàn bộ dependencies.
4. **`[5/5] COPY hello_api.py .` cũng bị chạy lại (`DONE 0.0s`):** Mặc dù `hello_api.py` không đổi, nó đứng sau layer `[4/5]` vừa rebuild nên cũng phải tạo lại layer mới.

*(Đây là lý do trong `Dockerfile` cần đặt `COPY requirements.txt .` và `RUN pip install ...` **trước** `COPY` mã nguồn ứng dụng: code sửa thường xuyên sẽ chỉ rebuild layer copy code cuối cùng thay vì làm mất cache bước cài thư viện tốn thời gian.)*

---

## 4. Tổng kết Images đã Build

```text
IMAGE           ID             DISK USAGE   CONTENT SIZE
hello-api:1.0   525dcd7cb69f        213MB         51.9MB
hello-api:1.1   7e571bf6799a        213MB         51.9MB
hello-api:1.2   094fdea7a381        213MB         51.9MB
```
