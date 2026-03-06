# 🐾 Web Pet Care Shop – Nhóm 20

<p align="center">
  <img src="pet_shop_admin/CMS_Pet_Shop/banner.png" alt="Pet Shop Banner" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Spring%20Boot-3.5.5-brightgreen?logo=springboot" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react" alt="React"/>
  <img src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite" alt="Vite"/>
  <img src="https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk" alt="Java"/>
</p>

Hệ thống mua sắm đồ dùng và nhận nuôi dành cho thú cưng & dịch vụ đặt lịch chăm sóc thú cưng trực tuyến, bao gồm **Backend API**, **Frontend khách hàng (React)** và **Trang quản trị (CMS/Admin)**.

---

## 📁 Cấu trúc dự án

```
Web_Pet_Shop/
├── Pet_Shop_Backend/         # Spring Boot REST API
│   └── pet_shop_nhom20/
│       ├── src/main/java/    # Source code Java
│       ├── src/main/resources/
│       │   ├── application.properties.example  ← Cấu hình mẫu (sao chép thành .properties)
│       │   └── stucture.sql  # Schema database
│       └── pom.xml
│
├── pet_shop_React/           # Frontend dành cho khách hàng (React + Vite)
│   ├── src/
│   └── package.json
│
└── pet_shop_admin/           # Trang quản trị Admin (Vite + TypeScript)
    └── CMS_Pet_Shop/
        ├── src/
        ├── .env.example      ← Biến môi trường mẫu (sao chép thành .env)
        └── package.json
```

---

## ✨ Tính năng chính

### 👤 Khách hàng
- Đăng ký / Đăng nhập (JWT)
- Xem, tìm kiếm và lọc sản phẩm
- Giỏ hàng & đặt hàng
- Thanh toán qua **VNPay**
- Đặt lịch hẹn dịch vụ chăm sóc thú cưng
- Chatbot AI hỗ trợ tư vấn sản phẩm (Google Gemini + Qdrant)
- Xem lịch sử đơn hàng & lịch hẹn

### 🛠️ Quản trị (Admin CMS)
- Quản lý sản phẩm, danh mục, tồn kho
- Quản lý đơn hàng & trạng thái giao hàng
- Quản lý lịch hẹn dịch vụ
- Quản lý người dùng
- Thống kê doanh thu
- Upload ảnh qua **Cloudinary**
- Xuất dữ liệu Excel (Apache POI)

---

## 🛠️ Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| **Backend** | Java 21, Spring Boot 3.5.5, Spring Security (JWT), Spring Data JPA |
| **Frontend** | React 18, Vite, TypeScript |
| **Admin CMS** | Vite, TypeScript |
| **Database** | MySQL 8 |
| **ORM** | Hibernate, MapStruct, Lombok |
| **Cache** | Caffeine Cache |
| **Upload ảnh** | Cloudinary |
| **Email** | Gmail SMTP (Spring Mail) |
| **Thanh toán** | VNPay |
| **AI / Chatbot** | Google Gemini API, Qdrant (Vector DB) |
| **API Docs** | Swagger UI (SpringDoc OpenAPI) |

---

## 🚀 Hướng dẫn cài đặt & chạy

### Yêu cầu hệ thống
- Java 21+
- Node.js 18+
- MySQL 8+
- Maven 3.9+

---

### 1️⃣ Backend (Spring Boot)

```bash
cd Pet_Shop_Backend/pet_shop_nhom20
```

**Bước 1** – Tạo file cấu hình từ mẫu:
```bash
# Windows
copy src\main\resources\application.properties.example src\main\resources\application.properties

# Linux / macOS
cp src/main/resources/application.properties.example src/main/resources/application.properties
```

**Bước 2** – Chỉnh sửa `application.properties` và điền các giá trị thực:
- Database URL, username, password
- JWT secret key
- Gmail SMTP credentials (dùng App Password)
- Cloudinary API key
- VNPay credentials
- Gemini API key, Qdrant API key

**Bước 3** – Tạo database và import schema:
```sql
CREATE DATABASE pet_shop CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```
Sau đó chạy file `src/main/resources/stucture.sql` trong MySQL client.

**Bước 4** – Khởi động server:
```bash
./mvnw spring-boot:run
# hoặc trên Windows
mvnw.cmd spring-boot:run
```

Backend chạy tại: `http://localhost:8080`  
Swagger UI: `http://localhost:8080/swagger-ui.html`

---

### 2️⃣ Frontend – Khách hàng (React)

```bash
cd pet_shop_React
npm install
npm run dev
```

---

### 3️⃣ Frontend – Admin CMS (Vite)

```bash
cd pet_shop_admin/CMS_Pet_Shop
```

**Bước 1** – Tạo file `.env`:
```bash
# Windows
copy .env.example .env

# Linux / macOS
cp .env.example .env
```

**Bước 2** – Điền giá trị Cloudinary vào `.env`.

**Bước 3** – Chạy:
```bash
npm install
npm run dev
```

---

## 🔑 Biến môi trường & Bảo mật

> **⚠️ QUAN TRỌNG**: Các file sau chứa thông tin nhạy cảm và **KHÔNG được commit lên Git**:
> - `Pet_Shop_Backend/.../application.properties` – DB, JWT, email, API keys
> - `pet_shop_admin/CMS_Pet_Shop/.env` – Cloudinary credentials
>
> Thay vào đó, hãy sao chép từ file `.example` tương ứng và điền thông tin của bạn.

### Các dịch vụ bên ngoài cần đăng ký

| Dịch vụ | Mục đích | Link |
|---|---|---|
| Cloudinary | Upload & lưu trữ ảnh | [cloudinary.com](https://cloudinary.com) |
| VNPay Sandbox | Thanh toán trực tuyến | [sandbox.vnpayment.vn](https://sandbox.vnpayment.vn/devreg/) |
| Google Gemini | AI Chatbot | [aistudio.google.com](https://aistudio.google.com) |
| Qdrant Cloud | Vector Database | [cloud.qdrant.io](https://cloud.qdrant.io) |
| Gmail App Password | Gửi email | [myaccount.google.com](https://myaccount.google.com/apppasswords) |

---

## 📄 Tài liệu thêm

- [`API_UPLOAD_IMAGE_GUIDE.md`](Pet_Shop_Backend/pet_shop_nhom20/API_UPLOAD_IMAGE_GUIDE.md) – Hướng dẫn upload ảnh
- [`ARCHITECTURE_GUIDE.md`](pet_shop_admin/CMS_Pet_Shop/ARCHITECTURE_GUIDE.md) – Kiến trúc hệ thống Admin
- [`QUICK_START_GUIDE.md`](pet_shop_admin/CMS_Pet_Shop/QUICK_START_GUIDE.md) – Bắt đầu nhanh với Admin CMS

---

## 📑 Báo cáo dự án

Báo cáo đầy đủ bao gồm **phân tích yêu cầu, thiết kế cơ sở dữ liệu, thiết kế giao diện (UI/UX)** và tài liệu kỹ thuật:

👉 **[Xem báo cáo dự án](https://nuceedu-my.sharepoint.com/:w:/g/personal/0292767_st_huce_edu_vn/IQCKsb5z8HdERrKWHAzTb9MKAc0to1OYedsLwigHZ-OrhBg?e=wuDuEe)**

---

## 👥 Nhóm phát triển

Dự án được phát triển bởi **Nhóm 20**.

---

