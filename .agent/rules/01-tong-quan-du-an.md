---
trigger: always_on
---

# 01 · Tổng quan dự án

Website thương mại điện tử bán **thiết bị trắc địa** (surveying equipment) tại Việt Nam, phục vụ cả khách lẻ (B2C) và doanh nghiệp/công ty khảo sát, xây dựng (B2B).

> Đây là bộ quy tắc mẫu. Phần đánh dấu **[TÙY BIẾN]** là quyết định kinh doanh của cửa hàng gốc — sửa lại cho cửa hàng của bạn trước khi bắt đầu.

## Mục tiêu kinh doanh

Thiết bị trắc địa có giá trị cao, cần tư vấn kỹ thuật trước khi mua → **chuyển đổi chính là khách liên hệ trực tiếp qua Zalo và Hotline**, sau đó đội kinh doanh tư vấn và chốt đơn.

1. **Kích thích liên hệ qua Zalo** (ưu tiên số 1): mọi trang, mọi sản phẩm đều có nút "Chat Zalo" dễ thấy.
2. **Kích thích gọi Hotline**: số hotline luôn hiển thị, bấm gọi ngay trên mobile (`tel:`).
3. **Đo lường được**: mọi lượt bấm Zalo/Hotline được tracking theo trang và sản phẩm để biết sản phẩm nào tạo nhiều lead.
4. Kênh phụ: form yêu cầu báo giá (RFQ) cho B2B, giỏ hàng/đặt hàng online cho khách muốn tự mua (phụ kiện, hàng giá thấp).
5. Dịch vụ đi kèm: **cho thuê thiết bị**, **hiệu chuẩn**, sửa chữa, bảo hành — CTA cũng dẫn về Zalo/Hotline. **[TÙY BIẾN]** cửa hàng gốc dùng chữ "hiệu chuẩn", không dùng "kiểm định".
6. Xây dựng uy tín để khách yên tâm liên hệ: thông số chính xác, chứng nhận, tài liệu tải về, đánh giá khách hàng.

**Quy tắc thiết kế xuất phát từ mục tiêu**: khi phải chọn giữa "Thêm vào giỏ" và "Chat Zalo/Gọi ngay", nút liên hệ luôn là **CTA chính** (nổi bật hơn, đứng trước).

## Người dùng chính

- Kỹ sư trắc địa, đội khảo sát hiện trường — cần thông số chi tiết, so sánh nhanh, hay dùng điện thoại ngoài hiện trường.
- Bộ phận mua hàng doanh nghiệp — cần báo giá, hóa đơn VAT, mua theo dự án.
- Sinh viên/cá nhân — quan tâm giá, hàng cũ (đã qua sử dụng/demo).

## Người vận hành

Chủ shop/nhân viên **không chuyên kỹ thuật** → mọi nội dung (sản phẩm, banner, hotline, Zalo, giờ làm việc, chính sách, logo, ảnh bìa) phải **sửa được trong trang quản trị**, không cần sửa code hay deploy lại.

Hệ quả khi viết code:
- Không hard-code tên cửa hàng, số điện thoại, Zalo, địa chỉ, email, mã GTM trong view hay config — đọc từ `SiteSettings`.
- Văn bản hiển thị đặt trong `lang/vi/`, gọi qua `__()`.
- Khi thêm một tính năng có nội dung, hỏi: "Chủ shop sửa cái này ở đâu trong admin?" — nếu chưa có chỗ sửa thì tính năng chưa xong.

## Cách làm việc với AI trong dự án này

- Đọc toàn bộ thư mục `.agent/rules/` trước khi viết code. Khi rule mâu thuẫn với thói quen mặc định → **rule thắng**.
- Làm theo từng giai đoạn trong `.agent/workflows/` (gõ `/` trong Antigravity để chọn). Mỗi giai đoạn kết thúc bằng bước kiểm tra chất lượng.
- Trước khi báo hoàn thành: chạy `./vendor/bin/pint --test && ./vendor/bin/phpstan analyse && php artisan test`. Nếu lỗi → sửa, không báo "xong" khi test đỏ.
- Khi không chắc một quyết định kinh doanh (giá, chính sách, câu chữ cam kết) → **hỏi chủ dự án**, không tự bịa.
