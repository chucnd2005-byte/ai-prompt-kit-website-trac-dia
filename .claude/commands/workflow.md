---
description: Chạy một workflow trong .agent/workflows (vd. /workflow 02-catalog)
argument-hint: <tên-workflow> [ghi chú thêm]
---

Đọc file `.agent/workflows/` có tên bắt đầu bằng từ đầu tiên của: $ARGUMENTS

Nếu không tìm thấy, liệt kê các workflow có sẵn và hỏi tôi chọn cái nào.

Nếu tìm thấy: thực hiện đúng các bước trong file đó, tuân thủ toàn bộ quy tắc trong `.agent/rules/`. Phần còn lại của $ARGUMENTS (nếu có) là ghi chú bổ sung của tôi cho lần chạy này. Kết thúc bằng phần "Hoàn thành khi" của workflow và báo cáo trung thực những gì đạt/chưa đạt.
