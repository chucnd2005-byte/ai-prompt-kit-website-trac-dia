---
trigger: model_decision
description: Áp dụng khi làm trang công khai, SEO, ảnh, hiệu năng, accessibility, sitemap, JSON-LD
---

# 07 · SEO, hiệu năng & accessibility

## SEO

- Mỗi trang có title/description tiếng Việt (sửa được trong admin cho sản phẩm, danh mục, bài viết), Open Graph image, canonical URL — qua component `<x-seo>`.
- Structured data JSON-LD: `Product` (+ `Offer`, `AggregateRating`), `BreadcrumbList`, `Organization`, `LocalBusiness`, `FAQPage`. Sản phẩm giá "Liên hệ" → không xuất `Offer.price` giả.
- `sitemap.xml` sinh tự động hằng ngày qua scheduler; `robots.txt` chặn `/quan-tri`, `/gio-hang`, `/thanh-toan`, `/tai-khoan`.
- Trang lọc danh mục: canonical về URL sạch khi có tham số sắp xếp/phân trang không cần index.

## Hiệu năng

- Ảnh: tự sinh WebP nhiều kích thước khi upload; luôn có `width`/`height`, `loading="lazy"` (trừ ảnh hero/LCP: `fetchpriority="high"`), `srcset`/`sizes`, `alt` mô tả tiếng Việt.
- Production: `php artisan optimize`, `APP_DEBUG=false`, OPcache, nén gzip/brotli qua `.htaccess`, cache header dài cho `public/build/`.
- Mục tiêu Core Web Vitals: LCP < 2.5s, CLS < 0.1, INP < 200ms. Lighthouse mobile ≥ 90.
- Không tải script bên thứ ba (GTM, Pixel) trước khi khách đồng ý cookie.

## Accessibility

- HTML ngữ nghĩa (`header`, `nav`, `main`, `footer`, heading đúng thứ bậc — mỗi trang một `h1`).
- Toàn bộ thao tác dùng được bằng bàn phím, focus ring rõ ràng (`focus-visible:ring-2 ring-primary`).
- Nút chỉ có icon phải có `aria-label` tiếng Việt.
- Vùng chạm tối thiểu 44×44px trên mobile.
- Drawer/modal: khóa focus bên trong, `Esc` để đóng, trả focus về nút mở.
