---
description: Kiểm tra chất lượng trước khi báo hoàn thành hoặc trước khi deploy — test, phân tích tĩnh, giao diện, tracking, bảo mật
---

# Kiểm tra chất lượng

Chạy workflow này cuối mỗi giai đoạn và trước mỗi lần triển khai. Báo cáo trung thực: mục nào lỗi thì ghi lỗi kèm output, mục nào không kiểm tra được thì ghi rõ.

## 1. Tự động

```bash
./vendor/bin/pint --test
./vendor/bin/phpstan analyse
php artisan test
npm run build
```

Chạy thêm test trên MySQL/MariaDB (không chỉ SQLite) trước khi deploy.

## 2. Quét vi phạm quy tắc

- Mã hex trong Blade: tìm `#[0-9a-fA-F]{3,6}` trong `resources/views/` (ngoại trừ SVG đã định nghĩa sẵn).
- Số điện thoại hard-code: tìm chuỗi 10 chữ số bắt đầu 0 trong `resources/` và `app/`.
- Link `zalo.me` hoặc `tel:` không đi qua component `<x-contact.*>`.
- Text tiếng Việt trực tiếp trong Blade/PHP thay vì `__()`.
- File PHP thiếu `declare(strict_types=1)`.
- Logic nghiệp vụ trong controller/Livewire (truy vấn phức tạp, tính tiền) → chuyển vào Action.

## 3. Giao diện (dùng trình duyệt của IDE)

- 360px, 768px, 1280px · light & dark · không tràn ngang.
- Mỗi trang: thấy nút Zalo + Gọi ngay không cần cuộn/mở menu; thanh đáy mobile không che nội dung; floating contact không đè CTA.
- Bấm thử Zalo/Hotline: có bản ghi `contact_clicks`, có `contact_click` trong `dataLayer`, điều hướng không bị chặn.
- Trạng thái loading/empty/error; trang 404/500/503 có nút liên hệ.
- Bàn phím: Tab qua header, bộ lọc, drawer; focus ring rõ.
- Lighthouse mobile ≥ 90 cho trang chủ, danh mục, sản phẩm.

## 4. Bảo mật

- `.env` không nằm trong git. `APP_DEBUG=false` cho bản production.
- Form công khai có honeypot + throttle. Route tracking có throttle.
- Không có mật khẩu, API key, IP máy chủ trong file được commit.

## Kết quả

Trả về bảng: mục · kết quả (đạt/lỗi/chưa kiểm tra) · ghi chú. Sửa các lỗi tìm được rồi chạy lại phần tự động.
