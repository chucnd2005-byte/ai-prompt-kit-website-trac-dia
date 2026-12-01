---
description: Giai đoạn 2 — dữ liệu sản phẩm: danh mục, thương hiệu, sản phẩm, thông số có cấu trúc, ảnh, seeder mẫu
---

# Giai đoạn 2 · Catalog sản phẩm

Đọc lại rule 03 (nghiệp vụ) và 06 (quy ước code).

## Bước 1 — Migration & Model

- `categories` (cây `parent_id`, slug, mô tả, ảnh, SEO, sort_order, is_active), `brands` (slug, logo, mô tả, SEO).
- `products`: sku (unique), slug, name, category_id, brand_id, `price` (unsignedBigInteger **nullable** = "Liên hệ"), `compare_at_price`, `condition` (enum), `condition_percent`, `condition_note`, `stock_status` (enum), `warranty_months`, `is_rentable`, `is_featured`, `short_description`, `description`, `youtube_url`, SEO, `published_at`, soft delete. Index: price, brand_id, category_id, condition, published_at.
- `spec_definitions` (category_id, key, label, unit, group, data_type enum, is_filterable, options JSON, sort_order) và `product_specs` (product_id, spec_definition_id, `value`, `value_numeric` có index).
- `product_documents` (PDF: catalogue, hướng dẫn, chứng nhận), `product_price_changes` (lịch sử giá).
- Media: collection `images` (nhiều ảnh, conversion WebP `thumb`/`card`/`large`, queued), `cover`.
- Quan hệ + scope (`published()`, `inCategory()`, `filter(ProductFilters $filters)`), cast enum, accessor `display_price`.

## Bước 2 — Action

- `GetProductPageData`, `ProductFilters` (DTO), `BuildFilterFacets` (đếm theo brand, condition, khoảng giá, thông số filterable — chỉ trả giá trị có sản phẩm), `SearchProducts`, `SuggestProducts` (cho ô tìm kiếm).
- Observer `RecordsPriceChanges` khi giá đổi; `ClearsPublicCache` khi lưu.

## Bước 3 — Seeder

- Danh mục theo bảng rule 03 + `spec_definitions` cho từng danh mục (toàn đạc: độ chính xác góc, đo cạnh, tầm đo không gương/có gương, phóng đại, IP…; GNSS: số kênh, hệ vệ tinh, RTK H/V…).
- Thương hiệu (không logo thật — placeholder).
- 15–30 sản phẩm **ghi rõ "[Mẫu]"** trong tên, có cả sản phẩm giá "Liên hệ", hàng demo và hàng đã qua sử dụng. Không bịa thông số cho model có thật — dùng tên model giả hoặc thông số datasheet công khai.

## Bước 4 — Test

- Factory cho mọi model. Test filter theo brand/giá/thông số, facet count, slug tiếng Việt (`đ` → `d`), giá null hiển thị "Liên hệ", lịch sử giá được ghi.

## Hoàn thành khi

- `php artisan migrate:fresh --seed` chạy sạch trên MySQL/MariaDB.
- Không có N+1 (preventLazyLoading không báo lỗi khi chạy test).
- Kiểm tra chất lượng xanh.
