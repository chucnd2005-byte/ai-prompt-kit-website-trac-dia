---
trigger: always_on
---

# 09 · Những điều KHÔNG làm & bài học rút ra

## KHÔNG làm

- Không thêm package/tính năng vi phạm ràng buộc shared hosting (rule 02).
- Không hard-code màu, font, khoảng cách ngoài design tokens; không hard-code hotline, Zalo, địa chỉ.
- Không bịa thông số kỹ thuật sản phẩm thật — dữ liệu mẫu ghi rõ là mẫu.
- Không dùng ảnh/logo thương hiệu khi chưa có quyền; dùng placeholder.
- Không thêm thư viện mới khi thư viện hiện có đã đáp ứng; nếu cần, nêu lý do.
- Không popup chặn màn hình ngay khi vào trang, không autoplay video có tiếng.
- Không ẩn hotline/Zalo sau menu; không để CTA liên hệ kém nổi bật hơn "Thêm vào giỏ".
- Không tạo nút Zalo/Hotline thiếu tracking `trackContact()`.
- Không dùng màu `zalo`/`hotline` cho mục đích khác.
- Không sửa migration đã chạy trên production — tạo migration mới.
- Không báo "hoàn thành" khi chưa chạy Pint + PHPStan + test.

## Bài học từ lần xây dựng thực tế (đọc kỹ — đều đã từng xảy ra)

1. **Scaffold ghi đè file của bạn.** Bộ khung Laravel mới có sẵn `CLAUDE.md`, `AGENTS.md`, `README.md`. Copy/move khung vào thư mục dự án đã có file → **ghi đè mất bộ quy tắc**. Luôn tạo khung trong thư mục tạm, liệt kê file trùng (dry run, vd. `robocopy /L`) rồi mới gộp, **không ghi đè** `.agent/`, `CLAUDE.md`, `docs/`. Nên `git init` và commit bộ quy tắc trước khi scaffold.
2. **`env()` trả `null` sau `php artisan optimize`.** Mọi giá trị env dùng ngoài `config/*.php` (vd. `APP_PUBLIC_PATH` cho cách triển khai B) phải đưa vào config rồi đọc qua `config()`.
3. **Proxy/CDN phía trước (Cloudflare, Oneshield…) + ép HTTPS = lỗi 502.** Proxy kiểm tra máy chủ gốc qua HTTP; nếu Laravel redirect sang HTTPS, proxy coi máy chủ hỏng. Làm cờ `FORCE_HTTPS` trong `.env` (mặc định `false`), chỉ bật khi không có proxy.
4. **MariaDB hosting mặc định MyISAM** → không có khóa ngoại/transaction. Ép `InnoDB` trong config database.
5. **`bootstrap/cache/*.php` từ máy dev** chứa provider của package dev (Pail, Collision…). Đóng gói bản `--no-dev` mà giữ file này → site sập. Script build phải xóa `bootstrap/cache/*.php` rồi chạy `package:discover` sau `composer install --no-dev`.
6. **Windows PowerShell 5.1** coi output stderr của `npm`/`composer` là lỗi khi `$ErrorActionPreference='Stop'` → bọc lệnh native, kiểm tra `$LASTEXITCODE` thay vì dựa vào stderr.
7. **Cách triển khai B** (code ngoài `public_html`): sau mỗi lần cập nhật phải copy lại `public/` vào `public_html/` (giữ `uploads/`) và sửa lại đường dẫn trong `public_html/index.php`. Ghi việc này vào docs và script, đừng để nhớ bằng tay.
8. **CDN cache file tĩnh** (sitemap.xml, ảnh): nội dung mới có thể chưa hiện ngay — nhắc chủ shop purge cache ở panel.
9. **Tracking click trên mobile**: dùng `sendBeacon`, không `await fetch` trước khi mở Zalo — trình duyệt hủy request khi chuyển trang.
10. **Khóa site trong lúc nhập nội dung**: `php artisan down --secret="..."` + trang 503 có nút Zalo/Hotline, thay vì để Google index trang trống.
