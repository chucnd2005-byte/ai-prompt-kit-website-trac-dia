---
trigger: always_on
---

# 04 · Kênh liên hệ Zalo & Hotline + tracking (thành phần quan trọng nhất)

## Nguồn dữ liệu

- Số hotline, Zalo, giờ làm việc lấy từ `SiteSettings` (sửa trong admin) — **không hard-code** số điện thoại trong view.
- Helper trong `app/Support/helpers.php`:
  - `tel_url()` chuẩn hóa sang `tel:+84…`
  - `zalo_url()` tạo `https://zalo.me/<số>` từ `SiteSettings`
  - `format_phone()` hiển thị `0xxx xxx xxx`
  - `is_vn_phone()` validate (10 số, đầu 03/05/07/08/09)

## Component bắt buộc

Dùng component chung ở mọi nơi; **không tự tạo nút liên hệ riêng lẻ**:

- `<x-contact.zalo-button placement="..." :product="$product" />`
- `<x-contact.hotline-button placement="..." />`
- `<x-contact.floating-contact />` — cụm nút nổi góc phải dưới (desktop & mobile): icon Zalo + điện thoại, hiệu ứng "pulse" nhẹ (tắt khi `prefers-reduced-motion`). Không che nút CTA hay thanh so sánh.
- `<x-contact.mobile-contact-bar />` — thanh cố định đáy màn hình trên mobile, 2 nút chia đôi: `Chat Zalo` (xanh Zalo) · `Gọi ngay` (xanh lá, `tel:`). Trên trang sản phẩm, thanh kèm giá. Thêm `padding-bottom` cho `<body>` để thanh không che nội dung cuối trang.

Nhãn nút rõ ràng, hướng hành động: "Chat Zalo tư vấn", "Gọi ngay 0xxx xxx xxx", "Nhận báo giá qua Zalo".

## Hành vi

- Khi bấm Zalo từ trang sản phẩm: copy sẵn tên + mã SKU vào clipboard (Alpine) và hiện toast "Đã sao chép mã sản phẩm, dán vào Zalo để được tư vấn nhanh".
- Ngoài giờ làm việc (tính theo `SiteSettings`: giờ mở/đóng cửa, ngày làm việc, timezone `Asia/Ho_Chi_Minh`): vẫn hiển thị nút, kèm ghi chú "Để lại tin nhắn Zalo, chúng tôi phản hồi từ 8h sáng".
- Khối CTA liên hệ lặp lại ở: hero trang chủ, cuối mỗi section trang chủ, cuối trang danh mục, trang sản phẩm (cạnh giá), trang dịch vụ, footer, empty state (vd. không tìm thấy sản phẩm → "Chat Zalo để chúng tôi tìm giúp bạn"), trang lỗi 404/500/503.

## Tracking (bắt buộc cho mọi nút Zalo/Hotline)

Enum `ContactChannel` (`zalo`, `hotline`) và `ContactPlacement` (`top_bar`, `header`, `hero`, `section`, `floating`, `mobile_bar`, `pdp`, `card`, `category`, `empty_state`, `footer`, `error_page`, `other`).

Hàm `trackContact()` trong `resources/js/analytics.js`:

1. Đẩy sự kiện vào `dataLayer` (GTM/GA4/Pixel): `{ event: 'contact_click', channel, placement, product_sku?, page_path }`. Nếu chỉ dùng GA4 (không GTM) → gọi `gtag('event', ...)` với `transport_type: 'beacon'`.
2. Gửi `navigator.sendBeacon('/track/contact', FormData)` (fallback `fetch` với `keepalive: true`) → Action `RecordContactClick` lưu bảng `contact_clicks` → thống kê trong admin (top sản phẩm, top vị trí, theo ngày).

Quy tắc:
- Nút chỉ cần data attributes (`data-contact`, `data-placement`, `data-product-id`, `data-product-sku`, `data-copy`); một listener ủy quyền (event delegation) ở `document` bắt click → không phải gắn JS cho từng nút.
- **Tracking lỗi không được chặn điều hướng** sang Zalo/cuộc gọi: mọi bước bọc `try/catch`, fire-and-forget, không `preventDefault`.
- Route `/track/contact` có `throttle`, loại trừ khỏi responsecache, validate channel/placement bằng enum, bỏ qua bot.
- Widget admin: tổng lượt bấm hôm nay/7 ngày, biểu đồ theo ngày, top sản phẩm tạo lead, top vị trí.

## Header

- Thanh top nhỏ: email, giờ làm việc, link "Tra cứu bảo hành".
- Header chính (sticky): logo · ô tìm kiếm lớn (Livewire, gợi ý sản phẩm khi gõ) · **Hotline nổi bật** (icon + số điện thoại cỡ lớn, chữ "Tư vấn miễn phí") · **nút Chat Zalo** · tài khoản · giỏ hàng (badge số lượng).
- Mobile: header gọn gồm logo · tìm kiếm · icon gọi điện · menu; Zalo/Hotline chính nằm ở mobile contact bar.

## Không được

- Không ẩn hotline/Zalo sau menu hay cần nhiều thao tác mới thấy.
- Không để CTA liên hệ kém nổi bật hơn "Thêm vào giỏ".
- Không tạo nút Zalo/Hotline thiếu tracking.
- Không dùng màu `zalo`/`hotline` cho mục đích khác.
