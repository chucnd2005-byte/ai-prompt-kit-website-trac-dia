---
description: Giai đoạn 6 (mở rộng) — so sánh, báo giá RFQ, giỏ hàng & checkout, thanh toán VNPay/MoMo/VietQR, vận chuyển, cho thuê, tra cứu bảo hành
---

# Giai đoạn 6 · Kênh bán hàng phụ & dịch vụ

Làm **từng mục một**, mỗi mục là một lần chạy workflow (vd. "/06-ban-hang-mo-rong mục So sánh"). Nhắc lại: kênh chính vẫn là Zalo/Hotline — mọi bước dưới đây đều phải có "Cần hỗ trợ? Chat Zalo / Gọi hotline".

## A. So sánh sản phẩm (`/so-sanh`)
Livewire `CompareBar`: tối đa 4 sản phẩm (session), thanh nổi ở đáy (không đè mobile contact bar/floating contact), bảng thông số cạnh nhau, highlight khác biệt, chỉ so sánh trong cùng danh mục.

## B. Yêu cầu báo giá RFQ (`/bao-gia`)
Livewire `QuoteForm`: họ tên, công ty, MST (tùy chọn), số điện thoại (validate VN), email, danh sách sản phẩm + số lượng, ghi chú dự án, checkbox đồng ý xử lý dữ liệu. Honeypot + Turnstile + throttle. Action `CreateQuoteRequest` → lưu `quote_requests` → email cho shop (queue). Admin resource có trạng thái xử lý.

## C. Giỏ hàng & checkout (`/gio-hang`, `/thanh-toan`)
- Chỉ sản phẩm có giá mới thêm được vào giỏ. Livewire `CartDrawer`, giỏ theo session (gộp khi đăng nhập).
- Checkout 3 bước: Thông tin → Giao hàng (tỉnh/xã từ bảng `provinces`/`wards` hiện hành) → Thanh toán. Mua không cần đăng ký. Tùy chọn **xuất hóa đơn VAT** công ty. Tóm tắt đơn sticky.
- Action `PlaceOrder`: **tính lại giá ở server**, transaction, trừ tồn kho, mã đơn dễ đọc, `OrderStatus` theo rule 03.

## D. Thanh toán
- `app/Services/Payment/{VnPay,Momo}`: tạo URL thanh toán, xử lý return + IPN — **xác minh chữ ký, kiểm tra số tiền, idempotent**, route IPN loại trừ CSRF có kiểm soát, log đầy đủ.
- VietQR: hiển thị mã QR chuyển khoản với nội dung = mã đơn; admin xác nhận thủ công.
- COD.
- Test bằng sandbox/test key của cổng thanh toán; không bao giờ commit key thật.

## E. Vận chuyển
`app/Services/Shipping/{Ghn,Ghtk}`: tính phí theo địa chỉ + khối lượng, tạo vận đơn từ admin. Thiết bị giá trị cao → gợi ý "Liên hệ để giao tận nơi".

## F. Cho thuê (`/cho-thue`)
`rental_bookings`: thuê theo ngày/tuần/tháng, tiền đặt cọc, lịch trống thiết bị (không cho đặt trùng). CTA chính vẫn là Zalo.

## G. Dịch vụ & bảo hành (`/dich-vu`, `/tra-cuu-bao-hanh`)
- `service_requests` (hiệu chuẩn, sửa chữa) có form + CTA Zalo.
- Tra cứu bảo hành theo serial (`serial_numbers` + `warranties`): hiện sản phẩm, ngày mua, hạn bảo hành; throttle chống dò serial.

## Hoàn thành mỗi mục khi
- Có Action + test (kể cả case lỗi: chữ ký sai, số tiền sai, IPN gửi lặp, hết hàng, serial không tồn tại).
- Có resource admin để chủ shop xử lý.
- Kiểm tra chất lượng xanh.
