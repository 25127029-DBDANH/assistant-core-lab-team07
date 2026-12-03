# Lab 9 — H2 Reflection: The Twelve-Factor App

**Người thực hiện:** Đạt (`@EddieOuttaHere`) — Issue #99

---

> **Câu 1 (V. Build, release, run):** Dự án Study Assistant tách bạch nghiêm ngặt ba pha thông qua quy trình CI/CD: pha **Build** đóng gói mã nguồn và thư viện cố định thành immutable Docker image gắn tag `${{ github.sha }}` (hoặc release tag `0.9`), pha **Release** kết hợp image đó với tệp cấu hình `.env` riêng của từng môi trường mà không sửa code, và pha **Run** khởi chạy container độc lập qua `docker compose up`.

> **Câu 2 (X. Dev/prod parity):** Hệ thống thu hẹp tối đa khoảng cách giữa môi trường phát triển, kiểm thử CI và triển khai thực tế bằng cách dùng chung một Docker base image (`python:3.12-slim`), cùng kịch bản `compose.yaml` (hai service `api` và `ui` giao tiếp qua `http://api:8000`) và cùng cơ chế volume `assistant-data:/data`, đảm bảo ứng dụng chạy trên laptop, GitHub Actions và Staging cho hành vi hoàn toàn nhất quán.
