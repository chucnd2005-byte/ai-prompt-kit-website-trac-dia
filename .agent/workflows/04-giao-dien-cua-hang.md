---
description: Giai đoạn 4 — trang khách xem: trang chủ, danh mục + bộ lọc Livewire, chi tiết sản phẩm, thương hiệu, tìm kiếm
---

# Giai đoạn 4 · Giao diện cửa hàng

Đọc lại rule 04, 05, 07. Làm mobile-first, kiểm tra ở 360px sau mỗi trang.

## Trang chủ (`/`)

Hero (ảnh bìa từ admin, tiêu đề, CTA Chat Zalo + Gọi ngay) → danh mục nổi bật → sản phẩm nổi bật/mới → dịch vụ (cho thuê, hiệu chuẩn, sửa chữa) → con số uy tín → tin tức mới → khối CTA liên hệ cuối mỗi section. Dữ liệu qua Action `GetHomePageData`, cache trang.

## Danh mục (`/danh-muc/{slug}`) — Livewire `ProductFilter`

- Bộ lọc: thương hiệu, khoảng giá (enum `PriceRange`), tình trạng, thông số filterable của danh mục. Đồng bộ URL bằng `#[Url]`.
- Sắp xếp (enum `ProductSort`): phổ biến, mới nhất, giá tăng/giảm (sản phẩm "Liên hệ" xếp cuối khi sắp theo giá).
- Chip bộ lọc đang chọn + "Xóa tất cả"; drawer bộ lọc trên mobile; skeleton khi `wire:loading`; empty state có nút Zalo "để chúng tôi tìm giúp bạn".
- Render server lần đầu (không trang trắng chờ JS) để SEO.

## Chi tiết sản phẩm (`/san-pham/{slug}`)

Theo đúng mục PDP ở rule 05: gallery, khối giá + CTA (Zalo → Gọi ngay → phụ), khối cam kết, tabs (Mô tả · Thông số nhóm theo group, zebra · Tài liệu tải về · …), sản phẩm liên quan. Mobile contact bar kèm giá. JSON-LD `Product` + `BreadcrumbList`. Nút Zalo copy tên + SKU.

## Thương hiệu (`/thuong-hieu/{slug}`) · Tìm kiếm (`/tim-kiem?q=`)

- Thương hiệu: giới thiệu + lưới sản phẩm có lọc theo danh mục.
- Livewire `SearchBox` trong header: gợi ý khi gõ (debounce 300ms, tối đa 6 kết quả có ảnh + giá), Enter → trang kết quả. Không dấu vẫn tìm được ("toan dac" → "toàn đạc").

## Component sản phẩm

`components/product/`: `card`, `price`, `gallery`, `spec-table`, `spec-chips`, `condition-badge`, `grid`.

## Hoàn thành khi

- Test feature cho từng trang: 200, có nút Zalo/Hotline với đúng `placement`, title/canonical đúng, sản phẩm giá null không có "Thêm vào giỏ", lọc qua query string trả đúng kết quả, 404 cho slug sai.
- Tự kiểm tra ở 360px / 768px / 1280px, light & dark: không tràn ngang, thanh đáy mobile không che nội dung.
- Kiểm tra chất lượng xanh.
