# ☁️ MyMiniCloud - Hệ Thống Mô Phỏng Cloud Infrastructure

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

> **Đồ án cuối kỳ môn Điện toán đám mây**
>
> **Sinh viên:** Bùi Hương Giang
> **MSSV:** 52300193
>  **Sinh viên:** Phạm Thị Thùy An
> **MSSV:** 52300173
>  **Sinh viên:** Nguyễn Thị Mỹ Dung
> **MSSV:** 52300189

## 📖 Giới thiệu

**MyMiniCloud** là một dự án xây dựng hạ tầng đám mây thu nhỏ dựa trên công nghệ Containerization (Docker). Hệ thống bao gồm 9 thành phần máy chủ cốt lõi mô phỏng các dịch vụ thực tế như Web Hosting, API Backend, Database, Object Storage, IAM (Identity), DNS Server và hệ thống Giám sát (Monitoring).

Toàn bộ hệ thống hoạt động trong một mạng nội bộ ảo (`cloud-net`) và giao tiếp với bên ngoài thông qua một cổng duy nhất (API Gateway).

## 🏗️ Kiến trúc Hệ thống

Hệ thống bao gồm các container sau:

| Service | Image | Vai trò | Port (Host) |
| :--- | :--- | :--- | :--- |
| **Reverse Proxy** | `nginx:stable` | API Gateway, Load Balancer | `80` |
| **Web Frontend** | `hotensv/web:dev` | Web tĩnh, Blog cá nhân | `8080` |
| **App Backend** | `hotensv/app:dev` | Python Flask API | `8085` |
| **Database** | `mariadb:11` | Cơ sở dữ liệu quan hệ | `3306` |
| **Auth Server** | `keycloak` | Quản lý định danh (SSO) | `8081` |
| **Object Storage** | `minio` | Lưu trữ file (S3 compatible) | `9000/9001` |
| **DNS Server** | `bind9` | Phân giải tên miền nội bộ | `1053` |
| **Prometheus** | `prometheus` | Thu thập metrics giám sát | `9090` |
| **Grafana** | `grafana` | Dashboard trực quan hóa | `3000` |

---

## 🚀 Tính năng Nổi bật (Extensions)

Dự án đã hoàn thành **100% yêu cầu mở rộng**, bao gồm:

### 1. Web & App Layer
- ✅ **Web Blog:** Tích hợp giao diện Blog cá nhân với 3 bài viết HTML/CSS hoàn chỉnh.
- ✅ **Student API:** Phát triển endpoint `/student` trả về danh sách sinh viên từ file JSON.
- ✅ **Web Cluster:** Triển khai **2 Web Server** chạy song song.

### 2. Infrastructure Layer
- ✅ **Load Balancing:** Cấu hình Nginx **Round Robin** để chia tải giữa Web 1 và Web 2 (F5 đổi nội dung).
- ✅ **Proxy Routing:** Định tuyến thông minh: truy cập `/student/` (cổng 80) tự động chuyển vào Backend API.
- ✅ **DNS Tuning:** Tối ưu hóa Bind9 (tắt DNSSEC/Recursion) để khắc phục lỗi Timeout/SERVFAIL và thêm bản ghi `app-backend.cloud.local`.

### 3. Data & Management Layer
- ✅ **Database Init:** Tự động khởi tạo database `studentdb` và bảng dữ liệu khi start container.
- ✅ **Identity:** Cấu hình Realm, User và Client riêng trên Keycloak.
- ✅ **Storage:** Tạo Bucket và upload dữ liệu thực tế trên MinIO.
- ✅ **Full Monitoring:**
    - Prometheus giám sát thêm **Web Server**.
    - Grafana Dashboard vẽ biểu đồ **CPU, RAM, Network** theo thời gian thực.

---
### 4.video demo
https://youtu.be/6b5qlxIJpgo?si=tcKFl-TTMyVL_xPp
