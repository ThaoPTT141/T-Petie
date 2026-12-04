# 09. Đặc Tả Cơ Sở Dữ Liệu Production (`tpetie_app`)

> Tổng hợp lược đồ cơ sở dữ liệu PostgreSQL trên Supabase (quản lý qua Prisma ORM 5) phục vụ hệ thống [`www.tpetie.store`](https://www.tpetie.store/). Mọi bảng nằm trong schema riêng (VD: `tpetie_app`), không dùng `public`. Tiền tệ `VND` lưu dưới dạng số nguyên `BigInt`.

---

## 1. Nhóm Tài khoản & Xác thực

| Bảng (`@@map`) | Model | Mục đích & Trường quan trọng |
| :--- | :--- | :--- |
| `users` | `User` | Lưu thông tin khách hàng, `staff`, `admin`. Gồm `email`, `username`, `password` (bcrypt), `role` (`user`/`staff`/`admin`), `status` (`active`/`blocked`), `emailVerified`, `emailVerificationRequired`, `phone`, `address`, `city`, `points`, hồ sơ bé (`babyName`, `babyBirthDate`, `babyWeight`, `babyHeight`, `babyGender`, `recommendedSize`), `lastLoginAt`, `deletedAt`. |
| `accounts` | `Account` | Liên kết OAuth (Google) cho NextAuth (`provider`, `providerAccountId`, tokens). |
| `sessions` | `Session` | Phiên đăng nhập NextAuth (`sessionToken`, `userId`, `expires`). |
| `verification_tokens` | `VerificationToken` | Token xác thực / khôi phục tài khoản (`identifier`, `token`, `expires`). |

---

## 2. Nhóm Danh mục, Bộ sưu tập & Sản phẩm

| Bảng (`@@map`) | Model | Mục đích & Trường quan trọng |
| :--- | :--- | :--- |
| `categories` | `Category` | Cây danh mục đa cấp (`name`, `slug`, `imageUrl`, `parentId`, `sortOrder`, `isActive`). |
| `collections` | `Collection` | Bộ sưu tập & Lookbook (`slug`, `title`, `subtitle`, `story`, `bannerUrl`, `lookbookUrls[]`, `themeColor`, `accentColor`, `season`, `badge`, `showInMenu`, `showOnHome`, `sortOrder`, `isActive`). |
| `products` | `Product` | Sản phẩm chính (`sku`, `slug`, `name`, `categoryId`, `collectionId`, `subcategory`, `material`, `materialFeatures[]`, `description`, `specifications`, `promotion`, `orderNote`, `careInstructions[]`, `origin`, `colorName`, `colorHex`, `basePrice`, `originalPrice`, `discountPercent`, `saleCampaign`, `isBestSeller`, `isNewArrival`, `isSale`, `isActive`, `rating`, `reviewCount`). |
| `product_images` | `ProductImage` | Ảnh sản phẩm gắn theo thứ tự (`productId`, `url`, `altText`, `isPrimary`, `sortOrder`). |
| `product_variants` | `ProductVariant` | Biến thể kích cỡ & tồn kho (`productId`, `sku`, `size`, `weightRange`, `ageRange`, `price`, `stock`, `isActive`). Khóa duy nhất `[productId, size]`. |

---

## 3. Nhóm Bán hàng, Đơn hàng & Vận chuyển

| Bảng (`@@map`) | Model | Mục đích & Trường quan trọng |
| :--- | :--- | :--- |
| `commerce_settings` | `CommerceSetting` | Cấu hình phí vận chuyển (`shippingFee`) và ngưỡng miễn phí vận chuyển (`freeShippingThreshold`). |
| `coupons` | `Coupon` | Mã giảm giá (`code`, `type`, `value`, `minSubtotal`, `active`, `requiresLogin`, `startsAt`, `expiresAt`, `usageLimit`, `usedCount`). |
| `orders` | `Order` | Đơn hàng (`orderCode`, `userId`, `idempotencyKey`, thông tin người nhận `customerName`, `customerPhone`, `customerEmail`, `shippingAddress`, `city`, `district`, `ward`, `orderNote`, `source` kênh biết đến shop, `subtotal`, `shippingFee`, `discountAmount`, `couponCode`, `totalAmount`, `currency`, `paymentMethod`, `paymentStatus`, `orderStatus`, `completedAt`). |
| `order_items` | `OrderItem` | Chi tiết từng món trong đơn (`orderId`, `productId`, `variantId`, `productName`, `sku`, `size`, `quantity`, `unitPrice`, `totalPrice`). |
| `order_status_events` | `OrderStatusEvent` | Lịch sử chuyển trạng thái phục vụ timeline đơn hàng (`orderId`, `status`, `actor`: `admin`/`customer`/`system`, `note`, `createdAt`). |

---

## 4. Nhóm Đánh giá, Feedback & Nội dung động

| Bảng (`@@map`) | Model | Mục đích & Trường quan trọng |
| :--- | :--- | :--- |
| `product_reviews` | `ProductReview` | Đánh giá xác minh đã mua (`productId`, `userId`, `orderItemId`, `customerName`, `isAnonymous`, `rating`, `content`, `variantLabel`, `sizeFit`: `small`/`fit`/`large`, `imageUrls[]`, `editCount`, `isHidden`, `isFeatured`, phản hồi của shop `reply`, `repliedAt`, `repliedById`). |
| `customer_testimonials` | `CustomerTestimonial` | Ảnh chụp màn hình feedback khách hàng khen shop (`imageUrl`, `imageWidth`, `imageHeight`, `caption`, `productId`, `sortOrder`, `consentConfirmed`, `isPublished`, `createdById`). |
| `site_content` | `SiteContent` | Nội dung trang web chỉnh sửa từ Back-Office dạng JSON theo `key`: `home_hero`, `home_sections`, `home_layout`, `home_features`, `brand_assets`, `contact_info`, `sale_page`, `about_page`, `category_pages`, `testimonials_section`, `size_guide`. |
| `media_assets` | `MediaAsset` | Thư viện ảnh dùng chung trên Cloudinary (`url`, `publicId`, `folder`, `altText`, `width`, `height`, `bytes`, `format`, `uploadedById`). |

---

## 5. Nhóm Tác vụ nền, Email & Chống spam

| Bảng (`@@map`) | Model | Mục đích & Trường quan trọng |
| :--- | :--- | :--- |
| `export_jobs` | `ExportJob` | Tiến trình xuất file Excel đơn hàng chạy nền (`status`: `pending`/`processing`/`completed`/`failed`, `fileName`, `fileUrl`, `orderCount`, `error`). |
| `rate_limit_counters` | `RateLimitCounter` | Bộ đếm giới hạn tần suất request xuyên suốt các serverless instance (`key`, `count`, `expiresAt`). |
| `email_jobs` | `EmailJob` | Hàng đợi (Outbox) gửi email xác nhận đơn & trạng thái đơn hàng (`eventKey`, `orderId`, `eventId`, `recipient`, `kind`, `payload`, `status`, `attempts`, `nextAttemptAt`, `leaseUntil`, `leaseOwner`, `errorCode`, `sentAt`). |
