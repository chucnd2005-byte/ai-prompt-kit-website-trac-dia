---
trigger: glob
globs: resources/**/*
---

# 05 · Design system

## Định hướng

Hiện đại, chuyên nghiệp, **đáng tin cậy như một thương hiệu kỹ thuật** — gọn gàng, nhiều khoảng trắng, nhấn mạnh hình ảnh sản phẩm và thông số. Tránh phong cách "chợ" (quá nhiều banner nhấp nháy, màu đỏ chói, chữ chạy). Tham khảo tinh thần trang sản phẩm của các hãng thiết bị đo đạc lớn, kết hợp UX thương mại điện tử của các sàn lớn.

## Màu sắc

Token trong `resources/css/app.css` (`@theme`), dùng qua class Tailwind — **KHÔNG hard-code mã hex** trong Blade.

| Token | Light | Dark | Dùng cho |
|---|---|---|---|
| `--color-primary` | `#0B3D91` (navy kỹ thuật) | `#4C7DFF` | Nút chính, link, header |
| `--color-primary-foreground` | `#FFFFFF` | `#0A0F1C` | Chữ trên nền primary |
| `--color-accent` | `#F59E0B` (vàng cam hiện trường) | `#FBBF24` | CTA phụ, badge nổi bật |
| `--color-background` | `#FFFFFF` | `#0A0F1C` | Nền trang |
| `--color-surface` | `#F5F7FA` | `#111827` | Nền section, card |
| `--color-foreground` | `#0F172A` | `#E5E7EB` | Chữ chính |
| `--color-muted` | `#64748B` | `#94A3B8` | Chữ phụ, label |
| `--color-border` | `#E2E8F0` | `#1F2937` | Viền |
| `--color-success` | `#16A34A` | `#22C55E` | Còn hàng, thành công |
| `--color-warning` | `#D97706` | `#F59E0B` | Sắp hết hàng |
| `--color-danger` | `#DC2626` | `#EF4444` | Giá giảm, lỗi, hết hàng |
| `--color-zalo` | `#0068FF` | `#3B8BFF` | Chỉ dùng cho nút Zalo |
| `--color-hotline` | `#16A34A` | `#22C55E` | Chỉ dùng cho nút gọi Hotline |

- Màu `danger` chỉ dùng cho giá khuyến mãi và trạng thái lỗi — không dùng làm màu thương hiệu.
- Tương phản chữ/nền tối thiểu **WCAG AA (4.5:1)**.
- Nếu cho phép chủ shop đổi màu chủ đạo trong admin (`AppearanceSettings`), chỉ ghi đè biến CSS ở `<head>`, không sinh class động.

## Typography

- **Heading**: `Be Vietnam Pro` (600/700). **Body**: `Inter` (400/500), subset `vietnamese`. **Thông số/mã SKU**: `JetBrains Mono` hoặc `tabular-nums`.
- **Self-host font** (gói `@fontsource/*`, bundle qua Vite) — không phụ thuộc CDN; `font-display: swap`, preload font heading.
- Thang chữ: 12 / 14 / 16 (base) / 18 / 20 / 24 / 30 / 36 / 48.

## Layout & spacing

- Container tối đa `1280px` (`max-w-7xl`), padding ngang `16px` mobile / `24px` tablet / `32px` desktop.
- Spacing bội số 4px. Khoảng cách section trang chủ: `py-16` → `py-24` desktop.
- Bo góc: `rounded-lg` cho card/nút, `rounded-xl` cho khối lớn. Không bo quá tròn.
- Shadow nhẹ: `shadow-sm` mặc định, `shadow-md` khi hover card.
- Lưới sản phẩm: 2 cột (mobile) · 3 (tablet) · 4 (desktop).
- Breakpoints mobile-first: `sm 640` · `md 768` · `lg 1024` · `xl 1280`. Mọi trang phải dùng tốt ở **360px**.

## Component patterns

**Product card**: ảnh 1:1 nền trắng, sản phẩm căn giữa · badge góc trên ("Mới", "-15%", "Demo", "Cho thuê") · thương hiệu (nhỏ, muted) → tên (tối đa 2 dòng) → 2–3 thông số chính dạng chip (`2"` · `500 m` · `IP66`) · giá bán (đậm, primary) + giá gốc gạch ngang, hoặc "Liên hệ để có giá tốt" · hành động chính: nút **Chat Zalo** full width cuối card · hành động phụ (icon): So sánh · Yêu thích · Thêm vào giỏ.

**Trang sản phẩm (PDP)**:
- Trái: gallery (zoom, thumbnail, video YouTube nhúng lazy). Phải: tên, thương hiệu, SKU, đánh giá, giá, tình trạng kho, tình trạng hàng.
- Khối CTA theo thứ tự: (1) **Chat Zalo tư vấn & báo giá** (lớn, full width) (2) **Gọi ngay: 0xxx xxx xxx** (lớn, full width) (3) hàng phụ outline: Thêm vào giỏ · Yêu cầu báo giá qua form.
- Dòng nhấn mạnh dưới CTA: "Tư vấn kỹ thuật miễn phí · Báo giá trong 15 phút · Hỗ trợ giá dự án".
- Khối cam kết: Bảo hành X tháng · Hiệu chuẩn trước khi giao · Hỗ trợ kỹ thuật.
- Tabs: Mô tả · **Thông số kỹ thuật** (bảng nhóm theo hạng mục, zebra rows) · Phụ kiện đi kèm · Tài liệu tải về · Đánh giá · Hỏi đáp.
- Bên dưới: sản phẩm liên quan, phụ kiện tương thích.

**Trang danh mục**: sidebar bộ lọc (drawer trên mobile): thương hiệu, khoảng giá, tình trạng, thông số đặc thù theo danh mục. Bộ lọc Livewire đồng bộ URL query string (`#[Url]`). Sắp xếp: phổ biến, mới nhất, giá tăng/giảm. Chip bộ lọc đang chọn + "Xóa tất cả". Facet chỉ hiện giá trị có sản phẩm.

**So sánh**: tối đa 4 sản phẩm (session), bảng thông số cạnh nhau, highlight khác biệt, thanh so sánh nổi ở đáy.

**Checkout** (kênh phụ, mỗi bước có "Cần hỗ trợ? Chat Zalo / Gọi hotline"): tối đa 3 bước, **mua không cần đăng ký**, tóm tắt đơn hàng sticky bên phải.

**Trust elements**: logo hãng đại lý (khi có quyền), số năm kinh nghiệm, số khách hàng/dự án, đánh giá, chính sách đổi trả, logo "Đã thông báo Bộ Công Thương" ở footer.

## Trạng thái UI bắt buộc

Mọi khối dữ liệu có: **loading** (skeleton qua `wire:loading`, không spinner toàn trang), **empty state** (minh họa + gợi ý liên hệ Zalo), **error state** (thông báo thân thiện + nút thử lại). Có trang lỗi `404`, `419`, `429`, `500`, `503` tùy biến theo design, kèm nút Zalo/Hotline.

## Animation & dark mode

- Transition 150–250ms, hover card, drawer, toast (Alpine `x-transition`). Tôn trọng `prefers-reduced-motion`. Không carousel tự chạy nhanh, không parallax nặng.
- Dark mode qua class `dark` trên `<html>` (Alpine + localStorage, **script inline trong `<head>`** để tránh nháy). Mặc định theo hệ thống. Ảnh sản phẩm nền trắng giữ trong khung `bg-white rounded-lg`.

## Blade

- Tái sử dụng component trong `resources/views/components/` trước khi tạo mới.
- Không viết `<style>` inline hay CSS riêng khi Tailwind làm được.
- Không popup chặn màn hình ngay khi vào trang, không autoplay video có tiếng.
