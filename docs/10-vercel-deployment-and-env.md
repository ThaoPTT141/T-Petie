# 10. Hướng Dẫn Triển Khai Vercel, Supabase & Biến Môi Trường

> Tổng hợp quy trình thiết lập môi trường, kết nối Supabase PostgreSQL và cấu hình deploy lên Vercel cho phiên bản Production.

---

## 1. Cấu hình Vercel (`vercel.json` & Build Script)

- **Nền tảng:** 1 dự án Next.js 14 duy nhất trên Vercel (Node.js `22.x`).
- **Region:** Pin Vercel Functions tại `icn1` (Seoul) để gần cụm database Supabase `ap-northeast-2`, giảm độ trễ truy vấn.
- **Lệnh build:** `npm ci` và `npm run build` (`prisma generate && node scripts/build.cjs`).
  - Khi deploy **Production**, `scripts/build.cjs` kiểm tra đầy đủ biến môi trường rồi tự chạy `prisma migrate deploy` qua `DIRECT_URL` (không xóa dữ liệu).
  - Khi deploy **Preview**, mặc định bỏ qua migration để nhánh thử nghiệm không làm đổi schema database dùng chung (có thể ghi đè qua biến `MIGRATE_ON_BUILD`).
- **Cron Job:** Gọi `GET /api/cron/maintenance` mỗi ngày lúc `20:00 UTC` (03:00 sáng giờ Việt Nam).

---

## 2. Kết nối Database Supabase (`CONNECTION_STRING` vs `DIRECT_URL`)

Trong Supabase Dashboard → **Connect**, cần lấy đúng 2 chuỗi pooler cùng trỏ tới một `?schema=` (mặc định `tpetie_app`):

| Biến | Loại Pooler | Cổng | Tham số Query | Mục đích |
| :--- | :--- | :---: | :--- | :--- |
| `CONNECTION_STRING` | Transaction Pooler | `6543` | `?schema=tpetie_app&pgbouncer=true` | Ứng dụng chạy trên Vercel Serverless |
| `DIRECT_URL` | Session Pooler / Direct | `5432` | `?schema=tpetie_app` | Prisma CLI chạy `prisma migrate deploy` |

*(Chạy trên máy cá nhân có thể dùng cổng `5432` cho cả hai biến. Mật khẩu chứa ký tự đặc biệt `@`, `#`, `/`, `?` cần được URL-encode.)*

---

## 3. Danh sách Biến Môi Trường (`.env.example`)

> **Nguyên tắc bảo mật:** Không bao giờ đưa biến chứa `SECRET`, `PASSWORD`, `PRIVATE`, `API_KEY` hoặc `TOKEN` vào tiền tố `NEXT_PUBLIC_`, và không commit file `.env` / `.env.local` lên Git.

| Biến | Bắt buộc Production | Mô tả |
| :--- | :---: | :--- |
| `CONNECTION_STRING` | Có | URL Transaction Pooler Supabase (cổng 6543) |
| `DIRECT_URL` | Có | URL Session Pooler Supabase (cổng 5432) |
| `NEXTAUTH_URL` | Có | Domain HTTPS chính thức (VD: `https://www.tpetie.store`) |
| `NEXTAUTH_SECRET` | Có | Chuỗi ngẫu nhiên ký JWT (`openssl rand -base64 32`) |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Có | Lưu trữ ảnh & file Excel xuất báo cáo |
| `CRON_SECRET` | Có | Chuỗi ngẫu nhiên ≥ 16 ký tự xác thực `/api/cron/maintenance` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASSWORD` | Có | Gửi email xác thực, quên mật khẩu & thông báo đơn (VD: Gmail App Password, port `465`, secure `true`) |
| `MAIL_FROM_NAME`, `MAIL_BRAND_NAME`, `MAIL_FROM_ADDRESS`, `MAIL_REPLY_TO`, `MAIL_SITE_URL` | Tùy chọn | Tên hiển thị người gửi & URL gốc trong email |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Tùy chọn | Bật nút đăng nhập Google (`<domain>/api/auth/callback/google`) |
| `NEXT_PUBLIC_GA4_ID` | Tùy chọn | Mã đo lường Google Analytics 4 (`G-XXXXXXXXXX`); mặc định dùng `G-LF9P82Z9QM` ở production |
| `NEXT_PUBLIC_CLARITY_PROJECT_ID` | Tùy chọn | Mã dự án Microsoft Clarity Heatmap |
| `NEXT_PUBLIC_SITE_URL` | Tùy chọn | Origin cho Canonical URL, Sitemap & Robots |

---

## 4. Quy trình Khởi tạo & Giới hạn Nền tảng

1. **Khởi tạo DB mới:** chạy `npx prisma migrate deploy` → `npm run content:seed` (tùy chọn) → `npm run admin:create` (tạo tài khoản admin đầu tiên).
2. **Giới hạn Vercel Hobby & Serverless:**
   - Kích thước request tối đa `4.5 MB` (ảnh được nén ở trình duyệt trước khi upload; tối đa `4 MB`/ảnh admin hoặc tổng `4 MB` cho tối đa 5 ảnh review).
   - Thời gian chạy tối đa: route xuất Excel (`120s`), route cron (`60s`).
   - Cron Hobby chạy tối đa 1 lần/ngày (giúp giữ Supabase Free không bị ngủ đông vì có truy vấn mỗi ngày).
3. **Đo lường GA4:** Tự động loại trừ tài khoản Back-office (`/admin`, `/staff`) để số liệu chuyển đổi của khách hàng không bị nhiễu.
