---
trigger: always_on
---

# 03 · Kiến thức nghiệp vụ (domain)

## Danh mục sản phẩm chính

| Tiếng Việt | English | Ghi chú |
|---|---|---|
| Máy toàn đạc điện tử | Total Station | Sản phẩm chủ lực, giá cao |
| Máy định vị GNSS RTK | GNSS / RTK Receiver | Bán theo bộ (base + rover) hoặc lẻ |
| Máy thủy bình | Auto Level / Digital Level | Phân khúc giá rẻ – trung bình |
| Máy kinh vĩ | Theodolite | |
| Máy quét laser 3D | 3D Laser Scanner | Giá rất cao → thường "Liên hệ" |
| Thiết bị bay UAV khảo sát | Survey Drone / UAV | |
| Máy đo khoảng cách laser | Laser Distance Meter | |
| Máy cân bằng laser | Line / Rotary Laser | |
| Phần mềm trắc địa | Software / Field Controller | License, sổ tay điện tử |
| Phụ kiện | Accessories | Chân máy, gương, sào gương, pin, sạc, hộp máy |

**Thương hiệu phổ biến**: Leica, Trimble, Topcon, Sokkia, Nikon, South, Hi-Target, CHC Navigation, Stonex, GeoMax, Spectra, DJI (UAV).

## Thông số kỹ thuật quan trọng (hiển thị chuẩn, có đơn vị)

- **Độ chính xác góc**: `1"`, `2"`, `5"` (giây cung)
- **Độ chính xác đo cạnh**: `1.5 mm + 2 ppm`
- **Tầm đo không gương / có gương**: `500 m`, `3.500 m`
- **GNSS**: số kênh, hệ vệ tinh (GPS, GLONASS, Galileo, BeiDou, QZSS), độ chính xác RTK `8 mm + 1 ppm (H)`
- **Độ phóng đại ống kính**: `30x`
- **Chuẩn chống bụi nước**: `IP65`, `IP67`
- **Pin / thời gian hoạt động**, **trọng lượng**, **nhiệt độ hoạt động**

### Cách lưu thông số

- Lưu **có cấu trúc**: `spec_definitions` (theo danh mục: key, label, unit, group, data_type, is_filterable, options) + `product_specs` (giá trị). **Không** lưu thành một khối HTML.
- Thông số dùng để lọc (độ chính xác góc, tầm đo, thương hiệu, khoảng giá) phải là cột **có index, query được** (giá trị số lưu thêm cột `value_numeric`).
- Thông số dạng lựa chọn (vd. hệ vệ tinh, chuẩn IP) cho admin chọn từ danh sách định nghĩa sẵn để dữ liệu đồng nhất, lọc được.
- Hiển thị: luôn kèm đơn vị, có khoảng trắng giữa số và đơn vị (`500 m`, `1.5 mm + 2 ppm`), riêng giây cung viết liền (`2"`).

## Đặc thù nghiệp vụ

- **Giá "Liên hệ"**: sản phẩm có `price = null` → hiển thị "Liên hệ để có giá tốt" + nút **Chat Zalo** và **Gọi ngay**, không có "Thêm vào giỏ".
- **Tình trạng hàng** (enum `ProductCondition`): Mới 100% · Demo/trưng bày · Đã qua sử dụng (kèm % độ mới và ghi chú).
- **Serial number**: mỗi thiết bị bán ra gắn số serial, dùng cho tra cứu bảo hành.
- **Chứng nhận**: CO/CQ (nếu có), giấy hiệu chuẩn — cho phép tải PDF.
- **Bảo hành**: 12–36 tháng tùy hãng; trang tra cứu bảo hành theo serial.
- **Cho thuê**: thuê theo ngày/tuần/tháng, có tiền đặt cọc, lịch trống thiết bị.
- **Hóa đơn VAT**: checkout có tùy chọn xuất hóa đơn công ty (tên công ty, MST, địa chỉ, email nhận hóa đơn).
- **Combo/bộ**: ví dụ bộ GNSS RTK 1+1 (base + rover + sổ tay + phần mềm).
- **[TÙY BIẾN] Trả góp**: cửa hàng gốc **không áp dụng** trả góp → không hiển thị ước tính trả góp/tháng.
- **[TÙY BIẾN] Câu chữ cam kết**: cửa hàng gốc bán cả máy đã qua sử dụng và hàng gia công → **không** ghi "Chính hãng/CO-CQ" trong khối cam kết. Đổi lại nếu bạn chỉ bán hàng chính hãng.
- **Quản lý giá hàng loạt**: chủ shop cần một trang "Bảng giá" trong admin để sửa nhanh giá nhiều sản phẩm và điều chỉnh theo % ; lưu lịch sử thay đổi giá (`product_price_changes`).

## Data model (bảng chính)

`users` · `addresses` · `categories` (cây, `parent_id`) · `brands` · `products` · `product_variants` · `media` · `spec_definitions` · `product_specs` · `product_documents` (PDF) · `inventories` · `serial_numbers` · `carts` / `cart_items` · `orders` / `order_items` · `payments` · `shipments` · `quote_requests` (RFQ) · `rental_bookings` · `service_requests` (hiệu chuẩn/sửa chữa) · `warranties` · `reviews` · `coupons` · `posts` / `post_categories` · `pages` (chính sách, giới thiệu) · `banners` · `contact_clicks` · `settings` (spatie) · `provinces` / `wards`.

- Trạng thái đơn hàng: `pending → confirmed → processing → shipping → delivered` | `cancelled` | `refunded`.
- Soft delete (`deleted_at`) cho products, orders.
- Mọi bảng có `created_at`, `updated_at`. Charset `utf8mb4_unicode_ci`.
- Cột lọc/sắp xếp (giá, brand_id, category_id, giá trị thông số lọc được) phải có index.
- Giá lưu **số nguyên VND** (`unsignedBigInteger`), không dùng float/decimal.
- Địa giới hành chính: chọn tỉnh/xã theo danh mục hành chính Việt Nam **hiện hành** (seed vào DB, cập nhật được — không hard-code).

## Dữ liệu mẫu

- **Không bịa thông số kỹ thuật của sản phẩm thật.** Seeder ghi rõ là dữ liệu mẫu (vd. tên "[Mẫu] Máy toàn đạc ..."), thông số lấy từ datasheet chính hãng khi có.
- Không dùng ảnh/logo thương hiệu khi chưa có quyền; dùng placeholder.
