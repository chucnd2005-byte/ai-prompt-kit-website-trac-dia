---
trigger: always_on
---

# 06 · Quy ước code

## Chung

- **Ngôn ngữ**: code, tên biến, comment kỹ thuật bằng **tiếng Anh**; nội dung hiển thị bằng **tiếng Việt có dấu đầy đủ**, đặt trong `lang/vi/` và gọi qua `__()`.
- `declare(strict_types=1);` ở mọi file PHP. Khai báo type cho tham số, giá trị trả về, thuộc tính.
- **Controller mỏng**: Form Request validate → gọi class trong `app/Actions/` → trả view/redirect. Logic nghiệp vụ không nằm trong controller, Livewire component hay Blade.
- Trạng thái, loại dữ liệu dùng **PHP Enum** (`OrderStatus`, `ProductCondition`, `ContactChannel`…), cast trong Model; enum có method `label()` trả nhãn tiếng Việt.
- Eloquent: luôn eager load quan hệ; bật `Model::preventLazyLoading()` ở môi trường local để phát hiện N+1.
- Route model binding theo `slug`. Tạo slug bằng helper `vn_slug()` (bọc `Str::slug()` và xử lý `đ/Đ` → `d`).
- Phân quyền admin bằng **Policy**; mọi Filament resource gắn policy. Role qua enum `UserRole`.
- Đặt tên: class `PascalCase`, method/biến `camelCase`, bảng/cột `snake_case`, Blade view/component `kebab-case`.
- Không thêm thư viện mới khi thư viện hiện có đã đáp ứng; nếu cần, nêu lý do và kiểm tra ràng buộc hosting.
- Không sửa file migration đã chạy trên production — tạo migration mới.

## Helper định dạng (`app/Support/helpers.php`, autoload qua composer `files`)

| Helper | Ví dụ |
|---|---|
| `format_vnd(125000000)` | `125.000.000 ₫` (`NumberFormatter` ext-intl, locale `vi_VN`); `null` → "Liên hệ" |
| `format_spec('500', 'm')` | `500 m`; giây cung `2"` viết liền |
| `format_phone()` / `tel_url()` / `zalo_url()` / `is_vn_phone()` | xem rule 04 |
| `vn_slug()` | slug không dấu, `đ` → `d` |
| `site_settings()` | truy cập nhanh `SiteSettings` |

- **Ngày**: `dd/MM/yyyy`, `APP_TIMEZONE=Asia/Ho_Chi_Minh`, `APP_LOCALE=vi`.
- Mỗi helper có unit test (`tests/Unit/HelpersTest.php`).

## Settings (spatie/laravel-settings)

- `SiteSettings`: site_name, tagline, hotline, zalo, email, address, working_hours_text, open_time, close_time, working_days, company_name, tax_code, business_license_issued_on/by, bct_notice_url, mạng xã hội, gtm_id, ga4_id, years_experience, customers_count, meta_title, meta_description.
- `AppearanceSettings` (tùy chọn): logo, favicon, ảnh bìa, màu chủ đạo, menu header/footer.
- Thêm thuộc tính mới = tạo **settings migration mới** trong `database/settings/`, không sửa migration cũ.
- Trang admin `ManageSiteSettings` chia tab rõ ràng, có hint tiếng Việt dễ hiểu cho người không chuyên.

## Cache

- Cache trang khách xem (trang chủ, danh mục, sản phẩm, bài viết) bằng responsecache.
- **Observer xóa cache** tương ứng khi admin lưu Model/Settings (`ClearsPublicCache`).
- Không cache trang có form CSRF động, giỏ hàng, tài khoản, route tracking.

## Test (Pest)

- Feature test cho mỗi trang công khai (status 200, có nút Zalo/Hotline, đúng SEO), cho tracking, cho admin (truy cập theo role), cho upload ảnh.
- Test chạy mặc định SQLite in-memory; nên chạy thêm trên MySQL/MariaDB trước khi deploy (khác biệt collation, JSON, engine).
- Trước khi báo hoàn thành: `./vendor/bin/pint --test && ./vendor/bin/phpstan analyse && php artisan test`.
