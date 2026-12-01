---
trigger: always_on
---

# 02 · Tech stack & ràng buộc shared hosting

Chọn **PHP + MySQL** để chạy được trên **mọi gói hosting cPanel/DirectAdmin phổ thông tại Việt Nam** (Mắt Bão, PA Vietnam, Nhân Hòa, Tenten, AZDIGI, Vietnix, iNET…), và chuyển lên VPS khi cần mà không phải sửa code.

## Stack

| Lớp | Công nghệ |
|---|---|
| Framework | **Laravel** (bản ổn định mới nhất) |
| Ngôn ngữ | **PHP ≥ 8.4** (strict types) — nhiều package mới yêu cầu ≥ 8.4.1, kiểm tra hosting trước |
| Database | **MySQL 8** / MariaDB ≥ 10.6 (utf8mb4, **InnoDB**) |
| Giao diện | **Blade** + **Tailwind CSS v4** (build bằng **Vite**) |
| Tương tác | **Livewire 3+** (bộ lọc, giỏ hàng, so sánh, form) + **Alpine.js** (dropdown, drawer, toast) |
| Trang quản trị | **Filament** (bản mới nhất) — sản phẩm, thông số, đơn hàng, báo giá, cài đặt website |
| Cài đặt website | **spatie/laravel-settings** — hotline, Zalo, địa chỉ, giờ làm việc, GTM ID… sửa trong admin |
| Ảnh & file | **spatie/laravel-medialibrary** — tự tạo thumbnail WebP khi upload (GD/Imagick) |
| Icons | **Blade Icons** (bộ Lucide) + SVG Zalo tự thêm trong `resources/svg/` |
| Tìm kiếm | Laravel Scout driver `database` → Meilisearch khi lên VPS |
| SEO | **spatie/laravel-sitemap**, **spatie/schema-org** (JSON-LD) |
| Cache trang | **spatie/laravel-responsecache** (driver `file`) |
| Chống spam | **spatie/laravel-honeypot** + Cloudflare Turnstile + `throttle` middleware |
| Backup | **spatie/laravel-backup** (DB + uploads, chạy qua cron) |
| Email | SMTP của hosting hoặc dịch vụ SMTP (Resend, Brevo) |
| Liên hệ | Zalo (`https://zalo.me/<số hoặc OA ID>`), Hotline (`tel:`) |
| Analytics | **Google Tag Manager** + GA4, Facebook Pixel + bảng `contact_clicks` nội bộ |
| Thanh toán | **VNPay**, **MoMo**, **chuyển khoản VietQR**, **COD** |
| Vận chuyển | **GHN**, **GHTK** (API tính phí & tạo vận đơn) |
| Test & chất lượng | **Pest**, **Larastan** (PHPStan), **Laravel Pint** |
| Môi trường dev (Windows) | **Laragon** hoặc Laravel Herd (hoặc PHP/MariaDB portable) |

## Ràng buộc shared hosting (BẮT BUỘC)

Trước khi thêm package hoặc tính năng, kiểm tra:

- **Không cần Node.js trên server**: CSS/JS build sẵn ở máy local (`npm run build`) rồi upload `public/build/`.
- **Không có tiến trình chạy nền liên tục** (không supervisor, Horizon, Reverb/WebSocket, Octane).
  - Queue dùng driver `database`, chạy qua **cron mỗi phút**: `schedule:run` gọi `queue:work --stop-when-empty --max-time=50`.
- **Không dùng Redis/Memcached**: cache `file` hoặc `database`, session `file` hoặc `database`.
- **Không phụ thuộc** `exec`, `shell_exec`, `proc_open`, `symlink` (hosting hay tắt).
  - `storage:link` thất bại → fallback: disk `public` lưu thẳng vào `public/uploads` (env `PUBLIC_UPLOADS_IN_PUBLIC=true`).
- **Giới hạn tài nguyên**: thiết kế cho `memory_limit = 256M`, `max_execution_time = 60s`. Import/xử lý ảnh hàng loạt phải chia lô qua queue.
- **PHP extensions chỉ dùng loại phổ biến**: bcmath, ctype, curl, fileinfo, gd, intl, mbstring, openssl, pdo_mysql, tokenizer, xml, zip.
- **Document root** — hỗ trợ cả 2 cách triển khai:
  - (A) trỏ document root vào `public/`;
  - (B) code đặt ngoài `public_html`, nội dung `public/` copy vào `public_html`. Khi có env `APP_PUBLIC_PATH`, `bootstrap/app.php` gọi `$app->usePublicPath(...)` để cả web lẫn artisan/cron dùng đúng thư mục. **Lưu giá trị này qua `config()`** (vd. `config('app.public_path')`), vì sau `php artisan optimize` thì `env()` trả `null` ngoài file config.
  - **Không bao giờ** để toàn bộ project nằm trong `public_html`.
- **MariaDB trên hosting có thể mặc định MyISAM** → ép engine InnoDB trong `config/database.php` (env `DB_ENGINE=InnoDB`) để có khóa ngoại và transaction.
- **Mọi cấu hình môi trường đi qua `.env`**; cập nhật `.env.example` mỗi khi thêm biến. Cấu hình nghiệp vụ (hotline, Zalo…) đi qua Settings trong admin, không qua `.env`.
- Lên VPS chỉ cần đổi driver trong `.env` (cache/queue → redis, scout → meilisearch); **không viết code phụ thuộc driver cụ thể**.

## Lệnh thường dùng

```bash
composer install            # cài PHP dependencies
npm install                 # cài frontend dependencies
composer run dev            # chạy server + queue + vite cùng lúc (dev)
php artisan migrate --seed  # tạo bảng + dữ liệu mẫu
php artisan test            # chạy test (Pest)
./vendor/bin/pint           # format code
./vendor/bin/phpstan analyse  # kiểm tra kiểu tĩnh (Larastan)
npm run build               # build CSS/JS production vào public/build
php artisan optimize        # cache config/route/view (production)
```

Đóng gói bản triển khai: `scripts/build-release.ps1` (Windows) tạo `release.zip` gồm `vendor/` (no-dev) và `public/build/`, loại trừ `.env`, `node_modules/`, `storage/logs/`, `tests/`, thư mục ảnh upload và các thư mục cấu hình AI (`.agent/`, `.claude/`).

## Cấu trúc thư mục

```
app/
├── Enums/                    # OrderStatus, ProductCondition, ContactChannel, ContactPlacement...
├── Filament/                 # trang quản trị
│   ├── Resources/            # Product, Category, Brand, Order, QuoteRequest...
│   ├── Pages/ManageSiteSettings.php  # hotline, Zalo, địa chỉ, giờ làm việc, GTM
│   └── Widgets/              # thống kê lượt bấm Zalo/Hotline, đơn hàng, báo giá
├── Http/
│   ├── Controllers/          # mỏng: nhận request → gọi Action → trả view
│   └── Requests/             # Form Request validate
├── Livewire/                 # ProductFilter, CartDrawer, CompareBar, QuoteForm, SearchBox
├── Actions/                  # logic nghiệp vụ: PlaceOrder, CreateQuoteRequest, RecordContactClick...
├── Models/
├── Observers/                # xóa cache trang khi admin lưu
├── Policies/
├── Services/                 # Payment/VnPay, Payment/Momo, Shipping/Ghn, Shipping/Ghtk
├── Settings/SiteSettings.php # spatie/laravel-settings
└── Support/helpers.php       # format_vnd(), format_spec(), zalo_url(), tel_url()
database/{migrations,seeders,settings}/
resources/
├── css/app.css               # Tailwind + design tokens (@theme)
├── js/{app.js,analytics.js}  # Alpine, Livewire, trackContact()
├── svg/                      # icon Zalo, logo...
└── views/
    ├── layouts/app.blade.php
    ├── components/{ui,layout,product,contact}/
    ├── livewire/
    └── pages/
routes/web.php
lang/vi/
scripts/build-release.ps1
docs/TRIEN-KHAI.md
```

**Quy ước URL** (slug tiếng Việt không dấu, gạch ngang):
`/san-pham/{slug}` · `/danh-muc/{slug}` · `/thuong-hieu/{slug}` · `/so-sanh` · `/gio-hang` · `/thanh-toan` · `/bao-gia` · `/cho-thue` · `/dich-vu` · `/tin-tuc` · `/tai-khoan` · `/tra-cuu-bao-hanh` · `/chinh-sach/{slug}`. Trang quản trị: `/quan-tri` (đổi được qua env).
