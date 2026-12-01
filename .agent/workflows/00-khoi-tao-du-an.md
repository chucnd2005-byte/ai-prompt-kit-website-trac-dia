---
description: Giai đoạn 0 — khởi tạo project Laravel, cài package, cấu hình môi trường (không ghi đè bộ quy tắc)
---

# Giai đoạn 0 · Khởi tạo dự án

Mục tiêu: một project Laravel chạy được ở local, đủ package theo rule 02, chưa có tính năng.

## Bước 1 — Bảo vệ bộ quy tắc

1. Nếu thư mục chưa là git repo: `git init` và commit thư mục `.agent/`, `CLAUDE.md`, `AGENTS.md`, `docs/` trước.
2. **Không** chạy `laravel new` / `composer create-project` trực tiếp vào thư mục này. Tạo khung trong thư mục tạm (vd. `../_scaffold`).
3. Liệt kê file trùng tên giữa khung và thư mục dự án. Với file trùng (`README.md`, `AGENTS.md`, `CLAUDE.md`…) → **giữ bản của dự án**, bỏ bản của khung. Báo cho tôi danh sách trước khi gộp.

## Bước 2 — Kiểm tra môi trường

- `php -v` (≥ 8.4), `composer -V`, `node -v`, MySQL/MariaDB đang chạy.
- Thiếu công cụ nào → hướng dẫn tôi cài (Laragon/Herd), không tự tải file thực thi từ nguồn lạ.

## Bước 3 — Cài package

Cài đúng danh sách rule 02 (Filament, spatie settings/medialibrary/sitemap/schema-org/responsecache/honeypot/backup, Blade Lucide icons, Livewire; dev: Pest, Larastan, Pint). Với mỗi package: kiểm tra yêu cầu PHP extension và không vi phạm ràng buộc hosting. Frontend: Tailwind v4 + `@tailwindcss/vite`, Alpine, `@fontsource/be-vietnam-pro`, `@fontsource/inter`, `@fontsource/jetbrains-mono`.

## Bước 4 — Cấu hình

- `.env` / `.env.example`: `APP_LOCALE=vi`, `APP_TIMEZONE=Asia/Ho_Chi_Minh`, `DB_CONNECTION=mysql`, charset `utf8mb4`, `DB_ENGINE=InnoDB`, cache/session/queue `database` hoặc `file`, `ADMIN_PATH=quan-tri`, `FORCE_HTTPS=false`, `PUBLIC_UPLOADS_IN_PUBLIC=false`, `APP_PUBLIC_PATH=` (trống).
- `bootstrap/app.php`: hỗ trợ `APP_PUBLIC_PATH` (đọc qua config, xem bài học #2 rule 09).
- `config/filesystems.php`: disk `public` trỏ `public/uploads` khi `PUBLIC_UPLOADS_IN_PUBLIC=true`.
- `AppServiceProvider`: `Model::preventLazyLoading(! app()->isProduction())`, `Model::shouldBeStrict()` ở local, ép HTTPS khi `FORCE_HTTPS=true`.
- `phpstan.neon` (Larastan, level ≥ 6), `pint.json` (preset laravel + `declare_strict_types`).
- `composer.json` autoload `files`: `app/Support/helpers.php`. Script `composer run dev` chạy server + queue + vite.
- `lang/vi/` (copy bản dịch validation/auth/pagination tiếng Việt).

## Hoàn thành khi

- `php artisan migrate` chạy được trên MySQL/MariaDB.
- `npm run build` thành công.
- `./vendor/bin/pint --test && ./vendor/bin/phpstan analyse && php artisan test` xanh.
- Liệt kê cho tôi những gì đã cài và các biến `.env` mới.
