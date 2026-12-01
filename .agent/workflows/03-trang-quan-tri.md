---
description: Giai đoạn 3 — trang quản trị Filament cho người không chuyên: sản phẩm, thông số, cài đặt website, giao diện, thống kê lượt liên hệ
---

# Giai đoạn 3 · Trang quản trị (Filament)

Người dùng admin là chủ shop **không chuyên kỹ thuật**. Mọi nhãn, hint, thông báo bằng tiếng Việt dễ hiểu; tránh thuật ngữ như "slug", "meta" — dùng "Đường dẫn", "Tiêu đề hiển thị trên Google".

## Bước 1 — Panel

- Đường dẫn từ env `ADMIN_PATH` (mặc định `quan-tri`), màu theo design token, logo từ settings, locale `vi`.
- Bật MFA (xác thực 2 lớp) cho tài khoản quản trị. Phân quyền theo `UserRole` + Policy cho mọi resource.
- Lệnh artisan tạo tài khoản admin đầu tiên (hỏi email/mật khẩu qua prompt, không hard-code).

## Bước 2 — Resource

- **Sản phẩm**: form chia tab (Thông tin chung · Giá & tình trạng · Thông số · Ảnh & video · Tài liệu · SEO). Tab Thông số tự hiện các trường theo `spec_definitions` của danh mục đã chọn (chọn từ danh sách khi là thông số dạng lựa chọn). Bảng có lọc theo danh mục/thương hiệu/tình trạng, nhân bản sản phẩm, xem trước trên web.
- **Danh mục** (cây), **Thương hiệu**, **Định nghĩa thông số** (cho phép tạo thông số mới ngay trong form sản phẩm).
- **Lượt liên hệ** (chỉ đọc): lọc theo kênh/vị trí/ngày/sản phẩm, xuất CSV.

## Bước 3 — Trang cài đặt

- `ManageSiteSettings`: tab Liên hệ (hotline, Zalo, email, địa chỉ, giờ làm việc) · Doanh nghiệp (tên công ty, MST, ngày/nơi cấp, link BCT) · Mạng xã hội · Analytics (GTM, GA4) · SEO mặc định · Uy tín (số năm kinh nghiệm, số khách hàng). Validate số điện thoại Việt Nam.
- `ManageAppearance` (tùy chọn): logo, favicon, ảnh bìa trang chủ, màu chủ đạo, menu.
- `PriceSheet` — bảng giá: sửa giá nhiều sản phẩm trên một màn hình, tăng/giảm theo % cho nhóm sản phẩm đã chọn (Action `AdjustProductPrices`, ghi lịch sử).

## Bước 4 — Dashboard

Widget: lượt bấm Zalo/Hotline hôm nay & 7 ngày (so với kỳ trước), biểu đồ theo ngày, top sản phẩm tạo lead, top vị trí, hoạt động gần đây, ô "viết nhanh bài tin tức".

## Bước 5 — Tài liệu cho chủ shop

Viết `docs/HUONG-DAN-QUAN-TRI.md` bằng tiếng Việt đơn giản: thêm sản phẩm, sửa giá, đổi hotline/Zalo, xem thống kê, bật 2 lớp bảo mật.

## Hoàn thành khi

- Test: khách không vào được `/quan-tri`; role không đủ quyền bị chặn; lưu settings → trang chủ hiện số mới (cache đã xóa); upload ảnh sinh conversion WebP.
- Kiểm tra chất lượng xanh.
