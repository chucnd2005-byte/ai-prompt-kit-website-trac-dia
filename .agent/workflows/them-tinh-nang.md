---
description: Quy trình chuẩn để thêm hoặc sửa một tính năng bất kỳ theo đúng quy tắc dự án
---

# Thêm / sửa một tính năng

Dùng khi yêu cầu không nằm gọn trong một giai đoạn có sẵn. Ví dụ: "/them-tinh-nang thêm danh sách yêu thích".

1. **Hiểu yêu cầu**: nhắc lại yêu cầu bằng 2–3 câu, nêu nó phục vụ mục tiêu kinh doanh nào (rule 01). Nếu có quyết định kinh doanh chưa rõ (câu chữ, chính sách, giá) → hỏi trước.
2. **Kiểm tra ràng buộc**: có cần package mới không? Có vi phạm hosting (rule 02) không? Có chỗ cho chủ shop sửa trong admin chưa?
3. **Lập kế hoạch ngắn**: migration, model/enum, Action, route/controller hoặc Livewire, view/component, resource admin, test. Tái sử dụng component có sẵn.
4. **Viết test trước** cho logic nghiệp vụ (Action) và case lỗi.
5. **Cài đặt** theo rule 04–06: controller mỏng, text qua `__()`, màu qua token, nút liên hệ qua `<x-contact.*>` có tracking, đủ trạng thái loading/empty/error.
6. **Cache**: trang mới có cần responsecache? Observer xóa cache khi admin lưu?
7. **Kiểm tra**: chạy `/07-kiem-tra-chat-luong` (ít nhất phần tự động + giao diện 360px).
8. **Báo cáo**: file đã đổi, biến `.env` mới (đã thêm vào `.env.example`?), migration mới, việc chủ shop cần làm trong admin, những gì chưa kiểm tra được.
