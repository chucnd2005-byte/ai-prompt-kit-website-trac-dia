---
trigger: always_on
---

# 08 · Bảo mật & pháp lý TMĐT Việt Nam

## Bảo mật

- `.env` không commit; `APP_DEBUG=false` và `APP_ENV=production` trên hosting. `.htaccess` chặn truy cập `.env`, `composer.*`, `storage/`, `vendor/` phòng trường hợp cấu hình document root sai.
- CSRF bật mặc định; form công khai (báo giá, liên hệ, đăng ký) có honeypot + Turnstile + `throttle`.
- Webhook/IPN thanh toán (VNPay, MoMo) **bắt buộc xác minh chữ ký** và kiểm tra số tiền trước khi cập nhật đơn; xử lý idempotent; route loại trừ khỏi CSRF có kiểm soát.
- Giá và tổng tiền **luôn tính lại ở server**, không tin dữ liệu từ client.
- Trang quản trị: đường dẫn tùy biến, bật xác thực 2 lớp (Filament MFA), phân quyền theo role.
- Nội dung rich text từ admin: lọc HTML trước khi in ra (whitelist thẻ), không `{!! !!}` dữ liệu thô.
- Upload: giới hạn loại file (ảnh, PDF) và dung lượng; tên file ngẫu nhiên.
- Backup tự động hằng ngày (DB + uploads) qua `spatie/laravel-backup`, giữ tối thiểu 7 bản; lưu thêm một bản ngoài hosting (Google Drive/S3).
- **AI không bao giờ** ghi mật khẩu, API key, IP máy chủ, thông tin SSH vào file được commit (kể cả docs). Dùng placeholder `<user>`, `<domain>`.

## Pháp lý website TMĐT tại Việt Nam

- Footer hiển thị đầy đủ thông tin doanh nghiệp: tên công ty, mã số thuế/số ĐKKD, ngày cấp, nơi cấp, địa chỉ, hotline, email (sửa trong `SiteSettings`).
- Đủ các trang chính sách: giới thiệu, bảo hành, đổi trả, vận chuyển, thanh toán, bảo mật thông tin, điều khoản sử dụng (bảng `pages`, link ở footer).
- Phải **thông báo website TMĐT bán hàng với Bộ Công Thương** (online.gov.vn) → gắn logo xác nhận ở footer (link cấu hình trong admin).
- Bảo vệ dữ liệu cá nhân theo pháp luật hiện hành: checkbox đồng ý khi thu thập thông tin, trang chính sách bảo mật, **cookie consent** trước khi bật Pixel/GA/GTM.
- Nội dung pháp lý cụ thể (điều khoản, chính sách) do chủ shop cung cấp/duyệt — AI chỉ dựng khung và gợi ý, ghi rõ "cần rà soát pháp lý".
