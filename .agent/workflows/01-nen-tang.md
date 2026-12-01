---
description: Giai đoạn 1 — nền tảng: Settings, helper, design tokens, layout, header/footer, nút Zalo/Hotline + tracking
---

# Giai đoạn 1 · Nền tảng & kênh liên hệ

Đọc lại rule 04 (liên hệ), 05 (design system), 06 (quy ước code) trước khi bắt đầu.

## Bước 1 — Settings & helper

- `app/Settings/SiteSettings.php` + settings migration với giá trị mẫu (số điện thoại mẫu `0900 000 000`, ghi chú "sửa trong admin").
- `app/Support/helpers.php`: `site_settings()`, `format_vnd()`, `format_spec()`, `format_phone()`, `tel_url()`, `zalo_url()`, `is_vn_phone()`, `vn_slug()`. Viết `tests/Unit/HelpersTest.php` trước (TDD) cho từng helper.
- Enums: `ContactChannel`, `ContactPlacement`, `UserRole` (có `label()` tiếng Việt).

## Bước 2 — Design tokens & font

- `resources/css/app.css`: `@import "tailwindcss"`, `@theme` với toàn bộ token màu (light), biến dark trong `.dark { ... }`, font family, `@custom-variant dark`.
- Import font `@fontsource/*` (subset vietnamese) trong `app.js`/`app.css`.
- Script inline chống nháy dark mode trong `<head>`.

## Bước 3 — Layout & component UI

- `layouts/app.blade.php`: `<x-seo>`, top bar, header sticky, `<main>`, footer, floating contact, mobile contact bar, toast container.
- `components/ui/`: button, badge, card, input, tabs, modal, skeleton, empty-state, breadcrumb.
- `components/layout/`: header (logo · tìm kiếm · hotline lớn · Chat Zalo · tài khoản · giỏ), footer (thông tin doanh nghiệp từ SiteSettings, link chính sách, logo BCT), mega-menu.

## Bước 4 — Kênh liên hệ + tracking

- `components/contact/`: `zalo-button`, `hotline-button`, `floating-contact`, `mobile-contact-bar` — chỉ dùng data attributes.
- `resources/js/analytics.js`: `trackContact()` + event delegation; copy tên + SKU vào clipboard và toast khi bấm Zalo ở PDP; ghi chú ngoài giờ làm việc.
- Migration + model `ContactClick` (channel, placement, product_id nullable, product_sku, page_path, referrer, ip_hash, user_agent, created_at; index theo ngày/product/placement).
- Route `POST /track/contact` → Form Request → Action `RecordContactClick`, có `throttle`, bỏ qua bot, loại khỏi responsecache.
- Trang lỗi `errors/404, 419, 429, 500, 503` dùng layout riêng nhẹ, có nút Zalo/Hotline.

## Bước 5 — Test

- Feature test: trang chủ tạm trả 200 và chứa link `zalo.me` + `tel:+84`; POST `/track/contact` lưu bản ghi; channel sai → 422; throttle hoạt động.

## Hoàn thành khi

- Mở trang chủ tạm ở 360px và desktop: thấy hotline ở header, Zalo + Gọi ngay ở thanh đáy mobile, cụm nút nổi.
- Bấm nút → có bản ghi trong `contact_clicks`, có sự kiện trong `window.dataLayer`.
- Kiểm tra chất lượng xanh.
