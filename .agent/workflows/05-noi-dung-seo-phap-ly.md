---
description: Giai đoạn 5 — tin tức, trang chính sách, SEO (sitemap, JSON-LD, robots), cookie consent, cache trang
---

# Giai đoạn 5 · Nội dung, SEO & pháp lý

Đọc lại rule 07 và 08.

## Bước 1 — Bài viết & trang

- `posts` + `post_categories` (trạng thái enum `PostStatus`: nháp/đã đăng/hẹn giờ, ảnh đại diện, SEO), trang `/tin-tuc`, `/tin-tuc/{slug}`, danh mục tin.
- `pages`: giới thiệu + 7 trang chính sách (bảo hành, đổi trả, vận chuyển, thanh toán, bảo mật thông tin, điều khoản sử dụng…) tại `/chinh-sach/{slug}`; seed khung nội dung ghi rõ "Nội dung mẫu — cần chủ shop rà soát".
- Rich text: lọc HTML qua helper `rich_content()` trước khi hiển thị.

## Bước 2 — SEO

- Component `<x-seo>`: title, description, canonical, OG image, robots.
- JSON-LD: `Organization`/`LocalBusiness` (từ SiteSettings) toàn site, `Product`, `BreadcrumbList`, `Article`, `FAQPage` khi có.
- Action `GenerateSitemap` chạy hằng ngày qua scheduler; `robots.txt` theo rule 07.

## Bước 3 — Cookie consent & analytics

- Banner đồng ý cookie (không chặn màn hình, có "Từ chối"). Chỉ nạp GTM/GA4/Pixel sau khi đồng ý; nếu không nhập mã GTM/GA thì không hiện banner.
- `trackContact()` vẫn ghi vào bảng nội bộ dù khách từ chối cookie (không dùng cookie, không lưu IP thô — chỉ hash).

## Bước 4 — Cache trang

- responsecache cho trang chủ, danh mục, sản phẩm, bài viết, trang chính sách. Observer xóa cache khi lưu Product/Category/Brand/Post/Page/Settings.
- Footer đủ thông tin doanh nghiệp + logo BCT (rule 08).

## Hoàn thành khi

- `/sitemap.xml` liệt kê sản phẩm, danh mục, bài viết, trang. `/robots.txt` đúng.
- Kiểm tra JSON-LD hợp lệ (Rich Results Test) cho 1 trang sản phẩm.
- Test: không có script GTM trong HTML khi chưa đồng ý; sửa bài viết → trang hiển thị bản mới.
- Kiểm tra chất lượng xanh.
