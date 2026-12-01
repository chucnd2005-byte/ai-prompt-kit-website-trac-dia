---
description: Đóng gói release.zip và triển khai lên shared hosting Việt Nam (cPanel/DirectAdmin/OnePanel) — cách A hoặc B, cron, SSL, kiểm tra sau triển khai
---

# Đóng gói & triển khai

Chạy `/07-kiem-tra-chat-luong` trước. AI **không** tự nhập mật khẩu hosting/DB — chủ dự án tự tạo database, trỏ DNS, cấp SSL trong panel; AI hướng dẫn và chạy lệnh qua SSH khi được cho phép.

## 1. Script đóng gói `scripts/build-release.ps1` (Windows)

Nếu chưa có, viết script:
1. `npm ci` + `npm run build`; `php artisan filament:assets`.
2. Copy project sang thư mục tạm, **loại trừ**: `.git`, `node_modules`, `vendor`, `tests`, `.agent`, `.claude`, `.vscode`, `.idea`, `storage/logs`, cache/session/view đã biên dịch, `storage/app/public|private`, `public/uploads`, `.env*`, `release.zip`, `*.log`, `public/hot`.
3. **Xóa `bootstrap/cache/*.php`** (bài học #5), tạo lại các thư mục runtime rỗng.
4. `composer install --no-dev --optimize-autoloader --no-scripts` rồi `php artisan package:discover`.
5. Nén bằng `tar.exe -a -c -f release.zip` (nhanh hơn Compress-Archive).
6. Bọc lệnh native để PowerShell 5.1 không coi stderr là lỗi (bài học #6).

## 2. Tài liệu `docs/TRIEN-KHAI.md` (tiếng Việt, cho người không chuyên)

1. Chọn gói hosting: bảng yêu cầu (PHP ≥ 8.4, extensions, MySQL 8/MariaDB 10.6+, SSH, cron mỗi phút, đổi được document root hoặc đặt file ngoài `public_html`, SSL miễn phí, ≥ 5 GB, máy chủ tại VN).
2. Mua & trỏ tên miền (nameserver hoặc bản ghi A `@`, `www`).
3. Tạo database (utf8mb4).
4. Upload code: **Cách A** document root → `public/`; **Cách B** code ở `~/<thu-muc-app>`, copy `public/` vào `public_html`, sửa đường dẫn trong `public_html/index.php`, đặt `APP_PUBLIC_PATH=/home/<user>/public_html` và `PUBLIC_UPLOADS_IN_PUBLIC=true`.
5. `.env` production: `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL=https://<domain>`, DB, mail, `FORCE_HTTPS` (**false nếu có proxy/CDN phía trước** — bài học #3).
6. Lệnh cài đặt (SSH): `php artisan key:generate`, `migrate --force`, `db:seed` lần đầu, tạo admin, `optimize`. Không có SSH → hướng dẫn thay thế.
7. Cron mỗi phút: `php /home/<user>/<thu-muc-app>/artisan schedule:run >> /dev/null 2>&1` (đường dẫn PHP đúng phiên bản của hosting).
8. SSL, backup (`backup:run`, `backup:list`, `DB_DUMP_BINARY_PATH` nếu thiếu mysqldump).
9. Khóa site khi nhập nội dung: `php artisan down --secret="..."`.
10. Checklist sau triển khai: trang chủ/danh mục/sản phẩm, nút Zalo/Gọi đúng số, thống kê lượt bấm, 7 trang chính sách, cookie banner, `/.env` trả 403/404, trang lỗi không lộ code, `sitemap.xml` + Search Console, PageSpeed, footer đủ thông tin + thông báo BCT.
11. Cập nhật phiên bản: build → `php artisan down` → upload giữ `.env` và uploads → (cách B: copy lại `public/`, sửa `index.php`) → `migrate --force && optimize && up`.
12. Khi nào lên VPS: chỉ đổi driver trong `.env` (redis, meilisearch).

## 3. Sau khi triển khai

- Chạy checklist mục 10 trên domain thật, báo kết quả từng mục.
- Ghi lại (ngoài git, hoặc trong memory riêng của IDE) các thông tin đặc thù của máy chủ — **không** commit IP, user, cổng SSH vào repo.
