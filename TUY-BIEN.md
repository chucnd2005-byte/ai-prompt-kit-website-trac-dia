# Tùy biến bộ prompt cho cửa hàng của bạn

Bộ quy tắc được viết cho một cửa hàng **thiết bị trắc địa**, nhưng phần lớn (Laravel trên shared hosting, chuyển đổi qua Zalo/Hotline, quản trị cho người không chuyên, pháp lý TMĐT Việt Nam) dùng được cho mọi shop bán hàng giá trị cao cần tư vấn: máy công trình, thiết bị y tế, máy CNC, thiết bị điện, nội thất cao cấp…

Sửa các chỗ sau **trước khi** chạy workflow `00-khoi-tao-du-an`.

## Bắt buộc xem lại

| File | Sửa gì |
|---|---|
| `.agent/rules/01-tong-quan-du-an.md` | Ngành hàng, mục tiêu, người dùng chính. Các chỗ **[TÙY BIẾN]** |
| `.agent/rules/03-nghiep-vu-trac-dia.md` | Danh mục, thương hiệu, thông số quan trọng, đặc thù nghiệp vụ (trả góp, cho thuê, bảo hành, câu chữ cam kết). Đổi tên file nếu đổi ngành, nhớ cập nhật `AGENTS.md` và `CLAUDE.md` |
| `.agent/rules/05-design-system.md` | Bảng màu (`primary`, `accent`), font, định hướng phong cách |
| `.agent/rules/02-tech-stack-va-hosting.md` | Cổng thanh toán, đơn vị vận chuyển, quy ước URL |

## Tùy chọn

- Bỏ tính năng không cần: xóa mục tương ứng trong `.agent/workflows/06-ban-hang-mo-rong.md` (vd. không cho thuê → bỏ mục F).
- Không dùng Zalo (bán ra nước ngoài)? Thay Zalo bằng Messenger/WhatsApp trong rule 04 — giữ nguyên nguyên tắc: kênh liên hệ là CTA chính, có component chung, có tracking.
- Đổi đường dẫn quản trị mặc định (`quan-tri`).

## Không nên bỏ

- Ràng buộc shared hosting (rule 02) — trừ khi chắc chắn chạy VPS.
- Tracking lượt liên hệ (rule 04) — đây là cách duy nhất biết sản phẩm nào tạo khách.
- Mục "Bài học rút ra" (rule 09) — đều là lỗi đã xảy ra thật.

## Giới hạn kích thước rule (Antigravity)

Mỗi file rule nên dưới ~12.000 ký tự. Nếu thêm nhiều nội dung, tách thành file mới (vd. `10-thanh-toan.md`) và thêm vào danh sách trong `AGENTS.md` + `CLAUDE.md`.
