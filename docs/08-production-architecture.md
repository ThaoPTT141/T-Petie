# 08. Kiến Trúc Hệ Thống Production — T'Petie (`www.tpetie.store`)

> Tài liệu tổng hợp kiến trúc vận hành thực tế của hệ thống web thương mại điện tử T'Petie (đối chiếu từ repo vận hành [`MinhToanSBO4/T-Petie`](https://github.com/MinhToanSBO4/T-Petie)).

---

## 1. Mô hình Runtime & Cấu trúc lớp

T'Petie vận hành theo kiến trúc **Full-stack Next.js 14 (App Router)** hợp nhất giao diện người dùng (Storefront + Back-Office) và API trong cùng một dự án, không tách backend riêng.

```text
Browser ──HTTP──► Route Handlers (src/app/api) ──► Services (src/server) ──► Prisma ──► PostgreSQL (Supabase)
Server Components (src/app) ──────────────────────► Services (src/server) ──► Prisma ──► PostgreSQL (Supabase)
                                                                          └──► Cloudinary (Ảnh & File Excel)
Vercel Cron (hàng ngày) ──GET /api/cron/maintenance──► Dọn dẹp & hoàn tất đơn quá hạn
```

| Thư mục / Tệp | Vai trò | Truy cập Database |
| :--- | :--- | :--- |
| `src/app/api` | Route Handlers xử lý HTTP API, kiểm tra đầu vào, mã trạng thái | Qua `src/server` |
| `src/app` *(Server Components)* | Tải dữ liệu trang, render HTML phía máy chủ | Qua `src/server` |
| `src/server` | Logic nghiệp vụ, Prisma client, Auth, giao dịch đơn hàng, rate limit, Cloudinary | Có (`import 'server-only'`) |
| `src/middleware.ts` | Điều hướng phân quyền theo session token (`/`, `/admin`, `/staff`) | Không |
| `src/components`, `src/context`, `src/hooks`, `src/client` | Giao diện và trạng thái phía trình duyệt | Không |
| `src/lib` | Hàm thuần, hằng số, kiểm tra dữ liệu, định dạng dùng chung | Không |
| `prisma/` | Lược đồ (`schema.prisma`) và các bản SQL migration | Chỉ Prisma CLI |

---

## 2. Xác thực & Phân quyền (Authentication & Roles)

- **Công nghệ:** NextAuth.js 4 dùng JWT session (thời hạn **7 ngày**), mật khẩu băm bằng `bcrypt`.
- **3 vai trò (Roles):** `user` (khách hàng), `staff` (nhân viên), `admin` (quản trị viên).
  - Tài khoản `admin` tạo qua CLI tương tác (`npm run admin:create`), **không** cấu hình qua biến môi trường.
  - Tài khoản `staff` do admin tạo tại `/admin/staff`.
- **Đăng nhập:** Hỗ trợ email/username + mật khẩu (có giới hạn số lần thử theo tài khoản và IP) và tùy chọn **Google OAuth** (chỉ bật khi đủ `GOOGLE_CLIENT_ID` & `GOOGLE_CLIENT_SECRET`, chỉ áp dụng cho khách hàng — không tự liên kết tài khoản `admin`/`staff`).
- **Bảo vệ phiên đăng nhập:** JWT lưu dấu vân tay (fingerprint) của hash mật khẩu; khi đổi hoặc đặt lại mật khẩu, các phiên cũ tự hết hiệu lực. Snapshot tài khoản được cache tối đa 15 giây trên mỗi instance và tự xóa cache khi cập nhật vai trò/trạng thái/mật khẩu.
- **Middleware điều hướng:**
  - `admin` hoặc `staff` truy cập `/` được chuyển về khu vực quản trị tương ứng.
  - Khách chưa đăng nhập vào `/admin` hoặc `/staff` chuyển về `/login`; khách hàng thường chuyển về `/dashboard`.

---

## 3. Luồng Đặt hàng & Vòng đời Đơn hàng

1. **Giỏ hàng & Báo giá:** Giỏ hàng lưu ở trình duyệt; giỏ hàng, "Mua ngay" và trang thanh toán gọi `POST /api/quote` để máy chủ tính lại giá, tồn kho, phí vận chuyển (`commerce_settings`) và mã giảm giá (`coupons`). Trình duyệt **không** tự quyết định tổng tiền cuối cùng.
2. **Tạo đơn (`POST /api/checkout`):** Kiểm tra origin, validate dữ liệu, áp dụng rate limit theo IP và số điện thoại. Trong cùng **1 transaction database**, hệ thống ghi nhận lượt dùng coupon, trừ tồn kho (`product_variants`) và tạo đơn hàng. Hỗ trợ `Idempotency-Key` để chống tạo trùng đơn khi gửi lại request.
3. **Phương thức thanh toán:** Thanh toán khi nhận hàng (**COD**).

### Vòng đời trạng thái đơn hàng

```text
PENDING ──► CONFIRMED ──► PROCESSING ──► SHIPPING ──► COMPLETED
   └──────────┴──────────────┴──────────────┴──────────► CANCELLED
```

- Mọi bước chuyển trạng thái đều ghi lịch sử vào `order_status_events` để hiển thị dòng thời gian cho khách.
- Hủy đơn tự động hoàn lại lượt dùng coupon và hoàn tồn kho (trừ lý do hết hàng hoặc hư hỏng khi vận chuyển).
- Khách có thể tự hủy khi đơn đang `PENDING` và tự xác nhận đã nhận hàng khi đơn đang `SHIPPING`.
- Đơn `SHIPPING` quá **7 ngày** tự động hoàn tất (`COMPLETED`) và đánh dấu đã thanh toán COD; sau khi hoàn tất, khách có **30 ngày** để đánh giá sản phẩm (tối đa 5 ảnh, được sửa 1 lần).

---

## 4. Tối ưu Cache & Tác vụ nền

- **Cache & Revalidate 24h:** Dữ liệu sản phẩm, bộ sưu tập, đánh giá, feedback, `site_content` và cấu hình bán hàng dùng `unstable_cache` kèm cache tag và thời hạn dự phòng **24 giờ (`revalidate = 86400`)** để giảm lưu lượng egress Supabase. Khi cập nhật qua Admin/Staff, hệ thống gọi `revalidateTag` / `revalidatePath` ngay lập tức.
- **Xuất Excel chạy nền (`POST /api/admin/export`):** Tạo bản ghi `export_jobs` và trả `202` ngay, xử lý xuất `.xlsx` bằng `exceljs` qua `waitUntil` (tối đa 120s), tải lên Cloudinary và tự xóa sau 7 ngày.
- **Cron bảo trì hàng ngày (`GET /api/cron/maintenance`):** Chạy lúc **20:00 UTC** (03:00 sáng giờ VN) với `Authorization: Bearer <CRON_SECRET>` để: hoàn tất đơn giao quá hạn, đánh dấu lỗi các tác vụ export treo quá 3 phút, xóa file export quá hạn 7 ngày và dọn `rate_limit_counters` hết hạn.

---

## 5. Bảo mật (Security)

- Từ chối các request thay đổi dữ liệu (state-changing) đến từ origin khác, kết hợp cookie `SameSite=Lax`.
- Rate limit lưu trong database (`rate_limit_counters`) áp dụng cho đăng nhập, đăng ký, báo giá, thanh toán, tra cứu đơn và đánh giá.
- Mật khẩu khách yêu cầu 12–128 ký tự (admin 16–128 ký tự).
- Thiết lập các HTTP Security Headers: `Content-Security-Policy`, `HSTS`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy` nghiêm ngặt.
