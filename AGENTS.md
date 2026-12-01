# AGENTS.md

Hướng dẫn cho AI coding agent (Antigravity, Claude Code, Cursor, Codex, Copilot…) khi làm việc trong dự án này.

Dự án: website thương mại điện tử bán **thiết bị trắc địa** tại Việt Nam — Laravel + Filament + Livewire + Tailwind, chạy trên shared hosting. Chuyển đổi chính là **khách liên hệ qua Zalo và Hotline**.

## Đọc trước khi viết code (theo thứ tự)

1. [.agent/rules/01-tong-quan-du-an.md](.agent/rules/01-tong-quan-du-an.md) — mục tiêu kinh doanh, người dùng
2. [.agent/rules/02-tech-stack-va-hosting.md](.agent/rules/02-tech-stack-va-hosting.md) — stack, ràng buộc shared hosting, cấu trúc thư mục
3. [.agent/rules/03-nghiep-vu-trac-dia.md](.agent/rules/03-nghiep-vu-trac-dia.md) — danh mục, thông số, data model
4. [.agent/rules/04-lien-he-zalo-hotline.md](.agent/rules/04-lien-he-zalo-hotline.md) — nút Zalo/Hotline + tracking (quan trọng nhất)
5. [.agent/rules/05-design-system.md](.agent/rules/05-design-system.md) — màu, font, layout, component
6. [.agent/rules/06-quy-uoc-code.md](.agent/rules/06-quy-uoc-code.md) — quy ước code, helper, settings, test
7. [.agent/rules/07-seo-hieu-nang-a11y.md](.agent/rules/07-seo-hieu-nang-a11y.md) — SEO, hiệu năng, accessibility
8. [.agent/rules/08-bao-mat-phap-ly.md](.agent/rules/08-bao-mat-phap-ly.md) — bảo mật, pháp lý TMĐT Việt Nam
9. [.agent/rules/09-khong-duoc-lam-va-bai-hoc.md](.agent/rules/09-khong-duoc-lam-va-bai-hoc.md) — điều cấm & bài học thực tế

## Quy trình xây dựng

Làm theo các giai đoạn trong [.agent/workflows/](.agent/workflows/), mỗi lần một giai đoạn:

`00-khoi-tao-du-an` → `01-nen-tang` → `02-catalog` → `03-trang-quan-tri` → `04-giao-dien-cua-hang` → `05-noi-dung-seo-phap-ly` → `06-ban-hang-mo-rong` → `07-kiem-tra-chat-luong` → `08-dong-goi-trien-khai`

Thêm tính năng lẻ: `them-tinh-nang`.

## Trước khi báo hoàn thành

```bash
./vendor/bin/pint --test && ./vendor/bin/phpstan analyse && php artisan test
```
