# 📱 PhoneStore — Website Thương Mại Điện Tử Bán Điện Thoại Full-Stack

Website thương mại điện tử bán điện thoại và phụ kiện được xây dựng theo kiến trúc Full-stack (**React + Node.js/Express + MongoDB**), đóng gói bằng **Docker Compose** và triển khai hoàn chỉnh lên nền tảng đám mây (**Vercel / Render / MongoDB Atlas / Cloudinary**).

- **🌐 Live Demo (Vercel):** [https://phone-store-project-jqkl.vercel.app/](https://phone-store-project-jqkl.vercel.app/)
- **📡 Backend API (Render):** [https://phonestore-backend-svug.onrender.com](https://phonestore-backend-svug.onrender.com)

---

## ✨ Tính năng nổi bật

- **Danh mục & Bộ lọc thông minh:** 52+ sản phẩm với các biến thể cấu hình/màu sắc; lọc theo thương hiệu, phân loại phụ kiện, tìm kiếm và sắp xếp theo giá / tên A–Z.
- **Phân trang & Tối ưu tải:** Phân trang phía server (`skip`, `limit`), Lazy Loading kết hợp `React Query` cache và Loading Skeleton mượt mà.
- **Xác thực & Bảo mật:** Đăng ký, đăng nhập bằng **JWT** + mã hóa mật khẩu **Bcrypt**; luồng **Quên mật khẩu & Xác thực OTP qua Email** (`Nodemailer`).
- **Thanh toán đa kênh (COD & VNPay):** Giỏ hàng đồng bộ trạng thái (`Zustand`), kiểm tra biểu mẫu bằng `React Hook Form + Zod`, tích hợp **Cổng thanh toán VNPay** (`vnpayController` + trang đối soát `VnpayReturnPage`).
- **Trợ lý ảo AI (Google Gemini):** Chatbot tích hợp `@google/generative-ai` kết hợp dữ liệu sản phẩm thực tế từ MongoDB để tư vấn cấu hình, so sánh sản phẩm trực tiếp trên giao diện.
- **Quản trị & Thống kê (Admin Dashboard):** Biểu đồ doanh thu (`Recharts`), quản lý đơn hàng, danh mục, người dùng và **Upload ảnh sản phẩm lên Cloudinary** (`multer-storage-cloudinary`).

---

## 🛠️ Công nghệ sử dụng (Tech Stack)

| Tầng | Công nghệ / Thư viện | Triển khai |
| --- | --- | --- |
| **Frontend** | React 19 (Vite), Tailwind CSS v4, Zustand, React Query, React Router DOM, React Hook Form + Zod, Recharts | **Vercel** |
| **Backend** | Node.js, Express.js, JWT, Bcrypt, Nodemailer, Google Gemini AI, VNPay Sandbox | **Render** |
| **Database** | MongoDB (Mongoose ODM) | **MongoDB Atlas** |
| **Media Storage** | Cloudinary + Multer | **Cloudinary Cloud** |
| **Container** | Docker, Docker Compose | Local / Cloud |

---

## 🚀 Chạy trên máy cá nhân (Docker)

Yêu cầu: [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```bash
git clone https://github.com/Quoc05/PhoneStoreProject.git
cd PhoneStoreProject
cp .env.example .env
```

Điền các biến môi trường cần thiết trong `.env` (`MONGO_URI`, `JWT_SECRET`, `CLOUDINARY_*`, `GEMINI_API_KEY`, `VNPAY_*`, `EMAIL_*`), sau đó khởi chạy:

```bash
docker-compose up
```

- **Frontend:** `http://localhost:5173`
- **Backend API:** `http://localhost:5000`

---

## 👥 Nhóm thực hiện (Đồ án môn Phát triển Giao diện Ứng dụng — IUH)

| Thành viên | Vai trò & Đóng góp chính |
| --- | --- |
| [**Nguyễn Trần Trọng Huy**](https://github.com/NguyenTranTrongHuy2912) | Full-stack Architecture, Backend Core, DevOps (Docker, Vercel, Render) |
| [**Nguyễn Văn Quốc**](https://github.com/Quoc05) | Frontend UI/UX (Tìm kiếm, Quên mật khẩu OTP, Trang thanh toán VNPay, Chatbot AI) & Tích hợp Backend (VNPay Controller, Gemini AI Chat, Cloudinary Upload, Email OTP) |
