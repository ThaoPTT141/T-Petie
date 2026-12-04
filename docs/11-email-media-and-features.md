# 11. Vận Hành Email SMTP, Media Cloudinary & Danh Mục Tính Năng

> Tổng hợp quy trình quản lý ảnh Cloudinary, gửi email giao dịch qua SMTP Outbox và toàn bộ danh mục tính năng Storefront + Back-Office của web [`www.tpetie.store`](https://www.tpetie.store/).

---

## 1. Quản lý Ảnh & Media trên Cloudinary

Toàn bộ ảnh nội dung website được lưu trên **Cloudinary** (`res.cloudinary.com`), database chỉ giữ URL và metadata trong bảng `media_assets`:

| Loại nội dung | Thư mục Cloudinary | Nơi lưu URL trong DB | Nơi quản lý |
| :--- | :--- | :--- | :--- |
| Ảnh sản phẩm, banner BST, lookbook, logo, trang chủ, sale, about, feedback | `tpetie/site` | `media_assets`, `collections`, `product_images`, `site_content`, `customer_testimonials` | `/admin/...` hoặc `/staff/...` |
| Ảnh đánh giá của khách hàng | `tpetie/reviews` | `product_reviews.imageUrls` | Khách tải lên khi viết review |
| File Excel xuất đơn hàng (`.xlsx`) | `tpetie/exports` | `export_jobs.fileUrl` | `/admin/exports` (tự xóa sau 7 ngày) |

- **Tối ưu tải ảnh:** Ảnh nén trên trình duyệt trước khi gửi (`src/client/image-compress.ts`, xóa thông tin EXIF/GPS); dùng custom loader `next/image` để tự động thêm `f_auto, q_auto` của Cloudinary mà không tốn hạn mức Vercel Image Optimization.
- **Bảo vệ xóa ảnh:** Không cho phép xóa ảnh trong thư viện khi còn sản phẩm, BST, khối nội dung hay feedback đang tham chiếu.

---

## 2. Hệ thống Email Giao dịch (SMTP + PostgreSQL Outbox)

- **Xác thực & Đặt lại mật khẩu:**
  - Khách đăng ký bằng email/mật khẩu phải xác thực email mới được đặt hàng (`/api/checkout` kiểm tra DB và trả `403 EMAIL_UNVERIFIED` nếu chưa xác thực). Khách đăng nhập Google đã xác thực tự động thỏa điều kiện.
  - Link bảo mật dùng token ngẫu nhiên 32 byte, chỉ lưu mã băm **SHA-256** trong DB (link xác thực hạn **24 giờ**, link đặt lại mật khẩu hạn **30 phút**). Tiêu thụ token qua `POST` cùng origin để tránh trình quét link tự làm mất hiệu lực.
  - Gửi lại email xác thực giới hạn: tối đa 1 lần / 60 giây, 5 lần / giờ mỗi tài khoản và 10 lần / 10 phút mỗi IP.
- **Thông báo đơn hàng qua Outbox (`email_jobs`):**
  - Job gửi email biên nhận/trạng thái được chèn trong cùng transaction tạo đơn hoặc đổi trạng thái đơn.
  - Các thay đổi trạng thái từ Back-office chờ qua cửa sổ hoàn tác **30 giây** rồi mới gửi một email trạng thái cuối cùng; khi xóa tài khoản khách hàng, các job chưa gửi bị hủy và ẩn dữ liệu người nhận.
- **Lệnh kiểm tra email:** `npm run email:verify` (kiểm tra kết nối SMTP không gửi thư thật), `npm run email:preview`, `npm run email:test`.

---

## 3. Danh mục Tính năng Đầy đủ trên Web Production

### A. Storefront (Dành cho Khách hàng)
- **Trang chủ & Khám phá:** Hero carousel, các khối sản phẩm tùy biến từ admin, Lookbook BST (`/collections`, `/collections/[slug]`), trang danh mục `/girls` (`dresses`, `tops`, `bottoms`, `sets`), trang khuyến mãi `/sale`.
- **Tìm kiếm & Điều hướng:** Tìm kiếm gợi ý tức thì, **hỗ trợ gõ không dấu tiếng Việt**; thanh điều hướng mobile kèm trang Giới thiệu (`/about`), Cửa hàng (`/stores`), Chính sách, và album Feedback khách hàng (`/feedback`).
- **SEO:** Tự động sinh `sitemap.xml`, `robots.txt`, Canonical URL và dữ liệu có cấu trúc (Structured Data).
- **Giỏ hàng & Thanh toán:** Giỏ hàng lưu trình duyệt + nút "Mua ngay" 1 sản phẩm; thanh toán COD cho cả khách vãng lai và thành viên; tự động kiểm tra tồn kho, phí ship và coupon từ server.
- **Đơn hàng & Đánh giá:**
  - `/order-lookup`: Tra cứu đơn không cần đăng nhập bằng Mã đơn + Số điện thoại.
  - `/orders`: Xem danh sách đơn theo trạng thái, timeline hành trình, hủy đơn (`PENDING`), xác nhận nhận hàng (`SHIPPING`), mua lại, và viết đánh giá kèm tối đa 5 ảnh trong vòng 30 ngày.
- **Tài khoản (`/dashboard`):** Quản lý thông tin cá nhân, địa chỉ mặc định, **Hồ sơ Bé Yêu** gợi ý size tự động theo cân nặng/chiều cao, đổi mật khẩu.

### B. Back-Office (`/admin` & `/staff`)
- **Dành cho cả Admin & Staff:** Xử lý đơn hàng (lọc trạng thái, chuyển nhanh nhiều bước, thao tác hàng loạt, hoàn tác trong thời gian ngắn), quản lý sản phẩm & biến thể size/tồn kho, quản lý BST, chỉnh sửa nội dung website (`site_content`), kiểm duyệt/trả lời đánh giá và ảnh feedback.
- **Chỉ dành cho Admin (`/admin`):** Dashboard doanh thu/thống kê tổng quan, quản lý khách hàng (hỗ trợ cấp mật khẩu tạm), quản lý tài khoản nhân viên (`/admin/staff`), cài đặt phí ship/ngưỡng freeship/mã giảm giá (`/admin/settings`), xuất file Excel đơn hàng chạy nền (`/admin/exports`).
