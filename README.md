<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=45&pause=1000&color=00e55b&center=true&vCenter=true&width=750&lines=VNTECH+SHOP;E-COMMERCE+SYSTEM;LARAVEL+12+%26+MONGODB)](https://git.io/typing-svg)

![PHP](https://img.shields.io/badge/PHP_8.4-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel_12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-8BC0D0?style=for-the-badge&logo=alpinedotjs&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white)

**Website thương mại điện tử bán Laptop & thiết bị công nghệ: Laravel 12, MongoDB, chatbot AI, Flash Sale và thanh toán MoMo.**

</div>

---

## Tính năng

**Khách hàng**
- Trang chủ có banner, Flash Sale đếm ngược, lọc theo danh mục và thương hiệu
- Chi tiết sản phẩm: chọn biến thể (RAM/SSD/màu), giá và thông số đổi theo biến thể, đánh giá kèm phản hồi
- So sánh sản phẩm, có AI phân tích
- Giỏ hàng, mua ngay, áp voucher, quản lý nhiều địa chỉ giao hàng
- Thanh toán COD hoặc MoMo (sandbox), theo dõi đơn hàng, in hoá đơn
- Đăng ký / quên mật khẩu / đổi email bằng OTP qua email, đăng nhập Google
- Chatbot AI tư vấn sản phẩm, tra cứu đơn hàng, voucher, chính sách

**Quản trị (`/admin/dashboard`)**
- Dashboard thống kê doanh thu, đơn hàng, sản phẩm bán chạy
- CRUD sản phẩm & biến thể (ảnh lưu trên Cloudinary), thương hiệu, danh mục, banner
- Quản lý đơn hàng, người dùng, voucher, Flash Sale, đánh giá

---

## Cài đặt

### 1. Yêu cầu

| Công cụ | Phiên bản |
|---|---|
| PHP | ≥ 8.4, có extension `mongodb` (`pecl install mongodb`) |
| Composer | 2.x |
| Node.js | ≥ 20 |
| MongoDB | MongoDB Atlas (miễn phí) hoặc MongoDB chạy local |

> Không muốn cài PHP/Node? Dùng Docker, xem [Chạy bằng Docker](#chạy-bằng-docker).

### 2. Clone & cài thư viện

```bash
git clone https://github.com/hcmue-hmduck/PHP_VNTech_Web.git
cd PHP_VNTech_Web
composer install
npm install
```

### 3. Cấu hình `.env`

```bash
cp .env.example .env
php artisan key:generate
```

Mở `.env` và điền các key theo bảng bên dưới. Trong `.env.example` mỗi nhóm đều ghi chú `[BẮT BUỘC]` hoặc `[TUỲ CHỌN]` và link lấy key.

| Nhóm | Biến cần điền | Dùng cho | Lấy ở đâu |
|---|---|---|---|
| **MongoDB** *(bắt buộc)* | `DB_DSN`, `DB_DATABASE` | Toàn bộ dữ liệu | [MongoDB Atlas](https://www.mongodb.com/atlas) → Connect → Drivers, hoặc `mongodb://127.0.0.1:27017` |
| **Brevo** *(bắt buộc cho OTP)* | `BREVO_API_KEY`, `MAIL_FROM_ADDRESS` | Đăng ký, quên mật khẩu, email đơn hàng | [Brevo → API keys](https://app.brevo.com/settings/keys/api). Sender phải được xác thực |
| **Cloudinary** *(bắt buộc cho upload ảnh)* | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Ảnh sản phẩm, avatar, banner | [Cloudinary Console](https://console.cloudinary.com) |
| OpenRouter *(tuỳ chọn)* | `OPENROUTER_API_KEY` | Chatbot AI, so sánh bằng AI | [openrouter.ai/keys](https://openrouter.ai/keys) |
| Google OAuth *(tuỳ chọn)* | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Đăng nhập Google | [Google Cloud Console](https://console.cloud.google.com/apis/credentials), redirect URI: `APP_URL/login/google/callback` |
| MoMo *(tuỳ chọn)* | `MOMO_PARTNER_CODE`, `MOMO_ACCESS_KEY`, `MOMO_SECRET_KEY` | Thanh toán MoMo | [MoMo Developers](https://developers.momo.vn) (sandbox) |
| Redis *(tuỳ chọn)* | `CACHE_STORE=redis`, `REDIS_URL` | Lưu OTP bằng Redis thay cho file | Upstash, Redis Cloud… |

> **Chỉ muốn chạy thử?** Chỉ cần điền MongoDB và đặt `MAIL_MAILER=log`. Mã OTP sẽ được ghi vào `storage/logs/laravel.log` thay vì gửi email.

### 4. Tạo dữ liệu mẫu

```bash
php artisan migrate --seed
```

Seeder **xoá sạch** dữ liệu cũ rồi nạp lại thương hiệu, danh mục, sản phẩm, người dùng, voucher, Flash Sale và đơn hàng mẫu.

*(Tuỳ chọn)* `SciptMongoDB.sql` là script `mongosh` tạo collection kèm schema validation và index:
`mongosh "<DB_DSN>" SciptMongoDB.sql`

### 5. Chạy

```bash
composer run dev
```

Lệnh này chạy cùng lúc `php artisan serve`, queue và Vite. Hoặc chạy riêng hai terminal: `php artisan serve` và `npm run dev`.

Mở **http://127.0.0.1:8000**

### Tài khoản mẫu

| Vai trò | Email | Mật khẩu |
|---|---|---|
| Admin | `admin@gmail.com` | `123456` |
| Khách hàng | `user1@gmail.com` | `123456` |

---

## Chạy bằng Docker

Chỉ cần Docker. Image dev đã có sẵn PHP 8.4 với extension `mongodb` và `redis`.

```bash
cp .env.example .env          # rồi điền key như bước 3
docker compose up -d --build
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate --seed
```

- App: http://127.0.0.1:8000
- Vite (HMR): cổng 5173

MongoDB không chạy trong Docker. Hãy dùng Atlas, hoặc trỏ `DB_DSN` tới `mongodb://host.docker.internal:27017` nếu MongoDB chạy trên máy host.

Build production: `Dockerfile` (Apache, tự build asset).

---

## Cấu trúc thư mục

```
app/
├── Ai/                 # Agent & Tool cho chatbot (laravel/ai)
├── Http/Controllers/   # Controller cho trang khách hàng & admin
├── Http/Middleware/    # isAdmin
├── Mail/               # Mailable: OTP, đơn hàng, liên hệ, phản hồi đánh giá
├── Models/             # Model MongoDB
└── Services/           # OtpService
config/                 # Cấu hình (ai.php, support_policies.php, ...)
database/
├── migrations/
└── seeders/            # Dữ liệu mẫu
resources/
├── css/, js/           # Tailwind, Alpine, chatbot (build bằng Vite)
└── views/
    ├── adminUI/        # Trang quản trị
    ├── auth/           # Đăng nhập, đăng ký, OTP
    ├── homeUI/         # Trang khách hàng
    ├── emails/         # Template email
    └── layouts/
routes/web.php          # Toàn bộ route
```

---

## Xử lý lỗi thường gặp

| Lỗi | Cách xử lý |
|---|---|
| `Class "MongoDB\Driver\Manager" not found` | Chưa cài extension: `pecl install mongodb`, thêm `extension=mongodb` vào `php.ini` |
| `Vite manifest not found` | Chạy `npm run dev` (dev) hoặc `npm run build` |
| `No application encryption key` | `php artisan key:generate` |
| Không nhận được OTP | Kiểm tra `BREVO_API_KEY` và sender đã xác thực, hoặc đặt `MAIL_MAILER=log` |
| Đổi `.env` không có tác dụng | `php artisan config:clear` |
