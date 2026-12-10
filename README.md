# Project VD2-VD3 — Hệ Thống Quản Lý Shop (Custom Login, OTP Mail, CRUD User & Product, Cloudinary)

> **Phạm vi bài tập (Hợp nhất Ví dụ 2 & Ví dụ 3):** Kết hợp hoàn chỉnh **Custom Login** (đăng nhập bằng `username` hoặc `email`, hiển thị `avatar` + `fullName` + `username` + `email` + `role` tại `header.html` sử dụng `thymeleaf-layout-dialect`) và **Hệ thống quản lý Shop** (Đăng ký & Quên mật khẩu xác nhận OTP 6 số qua Gmail SMTP, CRUD + tìm kiếm + phân trang `User` và `Product`, upload/xóa ảnh Cloudinary, đếm tổng User/Product và số Product của từng User). Sử dụng chung SQL Server database `webst9`.

---

## 1. Thiết Kế Cơ Sở Dữ Liệu (`webst9` — SQL Server)

### Sơ đồ quan hệ (ER Diagram)
```mermaid
erDiagram
    ROLES ||--o{ USERS : "has"
    USERS ||--o{ PRODUCTS : "owns"
    ROLES {
        bigint id PK
        varchar name UK
    }
    USERS {
        bigint id PK
        varchar username UK
        varchar email UK
        varchar password
        nvarchar full_name
        varchar images
        bit enabled
        datetime2 created_at
        bigint role_id FK
    }
    PRODUCTS {
        bigint id PK
        nvarchar name
        nvarchar description
        decimal price
        varchar image_url
        datetime2 created_at
        bigint user_id FK
    }
    OTP_TOKENS {
        bigint id PK
        varchar email
        varchar otp_hash
        varchar type
        datetime2 expires_at
        int attempts
        bit used
        datetime2 created_at
    }
```

### Chi tiết các bảng

#### Bảng `roles`
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | `PRIMARY KEY`, `IDENTITY` | Mã vai trò |
| `name` | `VARCHAR(30)` | `NOT NULL`, `UNIQUE` | `ROLE_USER`, `ROLE_ADMIN` |

#### Bảng `users`
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | `PRIMARY KEY`, `IDENTITY` | Mã người dùng |
| `username` | `VARCHAR(50)` | `NOT NULL`, `UNIQUE`, `INDEX` | Tên đăng nhập |
| `email` | `VARCHAR(150)` | `NOT NULL`, `UNIQUE`, `INDEX` | Email người dùng |
| `password` | `VARCHAR(255)` | `NOT NULL` | Mật khẩu mã hóa BCrypt |
| `full_name` | `NVARCHAR(500)` | | Họ và tên |
| `images` | `VARCHAR(500)` | | Đường dẫn ảnh đại diện |
| `enabled` | `BIT` | `NOT NULL` | Trạng thái kích hoạt (`false` khi mới đăng ký, `true` sau khi xác thực OTP) |
| `created_at` | `DATETIME2` | `NOT NULL` | Thời điểm tạo |
| `role_id` | `BIGINT` | `FOREIGN KEY` -> `roles(id)`, `NOT NULL` | Vai trò người dùng |

#### Bảng `products`
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | `PRIMARY KEY`, `IDENTITY` | Mã sản phẩm |
| `name` | `NVARCHAR(500)` | `NOT NULL`, `INDEX` | Tên sản phẩm |
| `description` | `NVARCHAR(2000)` | | Mô tả chi tiết |
| `price` | `DECIMAL(18,2)` | `NOT NULL` | Giá sản phẩm |
| `image_url` | `VARCHAR(1000)` | | Chuỗi `secure_url\|public_id` từ Cloudinary |
| `created_at` | `DATETIME2` | `NOT NULL` | Thời điểm tạo |
| `user_id` | `BIGINT` | `FOREIGN KEY` -> `users(id)`, `NOT NULL` | Chủ sở hữu sản phẩm (`1 User - N Product`) |

#### Bảng `otp_tokens`
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | `PRIMARY KEY`, `IDENTITY` | Mã token OTP |
| `email` | `VARCHAR(150)` | `NOT NULL`, `INDEX` | Email nhận OTP |
| `otp_hash` | `VARCHAR(100)` | `NOT NULL` | Mã OTP 6 số được hash bằng BCrypt |
| `type` | `VARCHAR(30)` | `NOT NULL`, `INDEX` | Loại OTP (`REGISTER` hoặc `RESET_PASSWORD`) |
| `expires_at` | `DATETIME2` | `NOT NULL` | Thời gian hết hạn (5 phút) |
| `attempts` | `INT` | `NOT NULL` | Số lần nhập sai (tối đa 5 lần) |
| `used` | `BIT` | `NOT NULL` | Đã sử dụng hay chưa |
| `created_at` | `DATETIME2` | `NOT NULL` | Thời điểm tạo |

---

## 2. Kiến Trúc Lớp MVC & Luồng Xử Lý

Ứng dụng tuân theo kiến trúc phân lớp chuẩn **Spring MVC + Service + Repository + Mapper**:

```text
Browser (Thymeleaf + Layout Dialect)
   │
   ▼
Security Filter Chain (CustomUserDetailsService + BCrypt + Session max=1)
   │
   ▼
Controllers (AuthController, HomeController, UserController, ProductController)
   │  ▲ (DTOs + Jakarta Validation)
   ▼  │
Services (AuthService, OtpService, EmailService, UserService, ProductService, CloudinaryService)
   │  ▲ (MapStruct: UserMapper, ProductMapper <-> Entity)
   ▼  │
Repositories (RoleRepository, UserRepository, ProductRepository, OtpTokenRepository)
   │
   ▼
SQL Server (webst9)  |  Gmail SMTP  |  Cloudinary
```

### Bảng định tuyến (Endpoints)
| Đường dẫn | Quyền truy cập | Chức năng |
| :--- | :--- | :--- |
| `/` | `permitAll` | Trang chủ Dashboard hiển thị tổng User & tổng Product |
| `/login` | `permitAll` | Đăng nhập bằng `username` hoặc `email` |
| `/register`, `/verify-otp`, `/resend-register-otp` | `permitAll` | Đăng ký tài khoản, gửi & xác thực OTP 6 số qua Gmail |
| `/forgot-password`, `/reset-password` | `permitAll` | Quên mật khẩu, xác nhận OTP & đặt lại mật khẩu |
| `/products/**` | `authenticated` | CRUD Product, tìm kiếm, phân trang, upload/xóa ảnh Cloudinary |
| `/users/**` | `hasRole('ADMIN')` | CRUD User, tìm kiếm, phân trang, đếm số Product của từng User |

---

## 3. Cấu Trúc Thư Mục

```text
project-vd2-vd3/
├── .env                                    # Cấu hình DB webst9, SERVER_PORT=8081, SMTP, Cloudinary
├── .gitignore                              # Loại trừ .env, target/, IDE files
├── pom.xml                                 # Maven: Spring Boot 4.2.0 (Java 21 LTS), MapStruct 1.6.3, Layout Dialect, Cloudinary
├── README.md                               # Báo cáo thiết kế & danh sách chức năng
└── src/main/
    ├── java/vn/iotstar/
    │   ├── ProjectVd2Vd3Application.java     # Entry point Spring Boot
    │   ├── config/
    │   │   ├── BrowserLauncher.java        # Tự động mở trình duyệt khi app khởi động xong
    │   │   ├── CloudinaryConfig.java       # Bean Cloudinary từ .env
    │   │   ├── DataInitializer.java        # Seed ROLE_USER, ROLE_ADMIN, admin & user01
    │   │   ├── EncodingConfig.java         # CharacterEncodingFilter UTF-8
    │   │   └── SecurityConfig.java         # Phân quyền, formLogin, logout, maximumSessions(1)
    │   ├── controller/
    │   │   ├── AuthController.java         # Login, Register, Verify OTP, Resend OTP, Forgot/Reset Password
    │   │   ├── HomeController.java         # Dashboard thống kê userCount, productCount
    │   │   ├── ProductController.java      # CRUD, Search, Pagination Product + Upload ảnh
    │   │   └── UserController.java         # CRUD, Search, Pagination User (ADMIN)
    │   ├── dto/
    │   │   ├── ForgotPasswordDTO.java
    │   │   ├── LoginDTO.java
    │   │   ├── ProductDTO.java
    │   │   ├── RegisterDTO.java
    │   │   ├── ResetPasswordDTO.java
    │   │   ├── UserDTO.java
    │   │   └── VerifyOtpDTO.java
    │   ├── entity/
    │   │   ├── OtpToken.java
    │   │   ├── Product.java
    │   │   ├── Role.java
    │   │   └── User.java
    │   ├── mapper/
    │   │   ├── ProductMapper.java          # MapStruct 2 chiều Product <-> ProductDTO
    │   │   └── UserMapper.java             # MapStruct 2 chiều User <-> UserDTO
    │   ├── repository/
    │   │   ├── OtpTokenRepository.java
    │   │   ├── ProductRepository.java
    │   │   ├── RoleRepository.java
    │   │   └── UserRepository.java
    │   ├── security/
    │   │   ├── CustomUserDetails.java      # Lưu id, username, email, fullName, images, role
    │   │   └── CustomUserDetailsService.java # Xác thực qua findByUsernameOrEmail
    │   └── service/
    │       ├── AuthService.java
    │       ├── CloudinaryService.java
    │       ├── CloudinaryUploadResult.java
    │       ├── EmailService.java
    │       ├── OtpService.java
    │       ├── ProductService.java
    │       ├── UserService.java
    │       └── impl/
    │           ├── AuthServiceImpl.java
    │           ├── CloudinaryServiceImpl.java
    │           ├── EmailServiceImpl.java
    │           ├── OtpServiceImpl.java
    │           ├── ProductServiceImpl.java
    │           └── UserServiceImpl.java
    └── resources/
        ├── application.properties
        ├── static/
        │   ├── css/app.css
        │   └── images/
        │       ├── avatar-default.png
        │       └── user.png
        └── templates/
            ├── auth/
            │   ├── forgot-password.html
            │   ├── login.html
            │   ├── register.html
            │   ├── reset-password.html
            │   └── verify-otp.html
            ├── fragments/
            │   ├── footer.html
            │   └── header.html             # Hiển thị avatar, fullName, username, email, role
            ├── layouts/
            │   └── layout.html             # Layout chính dùng thymeleaf-layout-dialect
            ├── products/
            │   ├── form.html
            │   └── list.html
            ├── users/
            │   ├── form.html
            │   └── list.html
            ├── error.html
            └── home.html
```

---

## 4. Tài Khoản Mẫu & Hướng Dẫn Chạy

### Tài khoản được seed tự động (`DataInitializer`)
- **Admin:** username `admin` / email `trungnh@hcmute.edu.vn` / password `123456` (`ROLE_ADMIN`)
- **User:** username `user01` / email `user01@gmail.com` / password `123456` (`ROLE_USER`)

### Cấu hình `.env` & Khởi chạy
1. Kết nối tới SQL Server Instance `MSI\MSSQLSERVER01` (hoặc `localhost` nếu dùng default instance), database **`webst9`**. Điền đầy đủ thông số trong `project-vd2-vd3/.env`:
   - `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` (hoặc cấu hình Windows Auth `integratedSecurity=true`).
   - `MAIL_USERNAME`, `MAIL_PASSWORD` (Gmail App Password để gửi OTP).
   - `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` (để upload/xóa ảnh sản phẩm).

> **Lưu ý về xử lý lỗi `/error`:** Spring Boot `BasicErrorController` tự động ánh xạ `/error` tới `templates/error.html` (tránh xung đột mapping với `ErrorController` tùy biến trên Spring Boot 4). Ảnh mặc định `avatar-default.png` và `user.png` đã được đặt sẵn trong `src/main/resources/static/images/`.
2. Chạy ứng dụng:
   ```bash
   mvn spring-boot:run
   ```
3. Trình duyệt mặc định sẽ **tự động mở** tại `http://localhost:8081` ngay sau khi ứng dụng khởi động xong (thông qua `BrowserLauncher`).

---

## 5. Danh Sách Chức Năng Đã Hoàn Thành

### Phần Hợp Nhất Ví Dụ 2 (Custom Login & Layout Dialect)
- [x] Đăng nhập bằng `username` hoặc `email` thông qua `CustomUserDetailsService` (`findByUsernameOrEmail`).
- [x] `CustomUserDetails` lưu đầy đủ `id`, `username`, `email`, `fullName`, `images`, `role`, `enabled`.
- [x] `header.html` hiển thị đầy đủ avatar (mặc định `/images/avatar-default.png` nếu trống), `fullName`, `username`, `email`, `role` và nút Đăng xuất.
- [x] Sử dụng `thymeleaf-layout-dialect` (`layout:decorate="~{layouts/layout}"`, `layout:fragment="content"`).

### Phần Hợp Nhất Ví Dụ 3 (Shop Management, OTP Mail, Cloudinary & MapStruct)
- [x] Đăng ký tài khoản, sinh OTP 6 số (`SecureRandom`), hash BCrypt lưu `otp_tokens` (hạn 5 phút, tối đa 5 lần thử), gửi OTP qua Gmail SMTP (`JavaMailSender`), xác nhận OTP & gửi lại OTP.
- [x] Quên mật khẩu: gửi OTP đặt lại mật khẩu qua Gmail, xác thực OTP và đổi mật khẩu mới.
- [x] Quản lý User (`/users/**`, chỉ `ADMIN`): CRUD User, tìm kiếm theo keyword, phân trang, đếm số lượng `Product` của từng User.
- [x] Quản lý Product (`/products/**`, yêu cầu đăng nhập): CRUD Product, tìm kiếm, phân trang, upload/cập nhật/xóa ảnh trên Cloudinary (lưu dạng `secure_url|public_id` và cắt chuỗi bằng `#strings.substringBefore` trên Thymeleaf).
- [x] Dashboard (`/`): Thống kê tổng số User (`userCount`) và tổng số Product (`productCount`).
- [x] Quản lý Session (`maximumSessions(1)`), mã hóa mật khẩu `BCryptPasswordEncoder`, UTF-8 filter (`EncodingConfig`), MapStruct mapper 2 chiều `Entity <-> DTO`.
- [x] Biên dịch thành công với `mvn clean compile`.
