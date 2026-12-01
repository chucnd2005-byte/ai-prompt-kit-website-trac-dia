# AI Prompt Kit · Website bán thiết bị trắc địa (Laravel)

Bộ **prompt engineering** (rules + workflows) để AI coding agent xây dựng từ đầu một website thương mại điện tử bán thiết bị kỹ thuật giá trị cao tại Việt Nam — tối ưu cho chuyển đổi qua **Zalo & Hotline**, chạy trên **shared hosting** giá rẻ, quản trị bằng **Filament** cho người không chuyên.

Dùng được với **Google Antigravity** (định dạng gốc), **Claude Code**, và mọi agent đọc `AGENTS.md` (Cursor, Codex, Copilot…).

> Bộ prompt được rút ra từ một dự án đã xây dựng và chạy thật. Phần "Bài học rút ra" trong `rules/09` là các lỗi đã gặp khi triển khai.

## Kết quả bạn nhận được

- Laravel + Filament + Livewire + Tailwind v4, PHP ≥ 8.4, MySQL/MariaDB — không cần Node/Redis/supervisor trên server.
- Nút **Chat Zalo / Gọi ngay** ở mọi trang (header, thẻ sản phẩm, trang sản phẩm, thanh đáy mobile, nút nổi, trang lỗi) + **thống kê lượt bấm** theo sản phẩm và vị trí trong admin.
- Catalog với **thông số kỹ thuật có cấu trúc**, bộ lọc theo thông số đồng bộ URL, giá "Liên hệ", hàng mới/demo/đã qua sử dụng.
- Trang quản trị tiếng Việt: sản phẩm, bảng giá sửa hàng loạt, cài đặt hotline/Zalo/giờ làm việc, giao diện, bài viết, trang chính sách.
- SEO (sitemap, JSON-LD, canonical), cache trang, dark mode, accessibility, cookie consent, footer đúng pháp lý TMĐT Việt Nam.
- Script đóng gói `release.zip` + hướng dẫn triển khai lên hosting cPanel/DirectAdmin/OnePanel.

## Cấu trúc

```
.
├── AGENTS.md                      # điểm vào chung cho mọi AI agent
├── CLAUDE.md                      # điểm vào cho Claude Code (import các rule)
├── TUY-BIEN.md                    # sửa gì để dùng cho cửa hàng/ngành hàng của bạn
├── .agent/
│   ├── rules/                     # quy tắc luôn áp dụng (Antigravity Rules)
│   │   ├── 01-tong-quan-du-an.md
│   │   ├── 02-tech-stack-va-hosting.md
│   │   ├── 03-nghiep-vu-trac-dia.md
│   │   ├── 04-lien-he-zalo-hotline.md
│   │   ├── 05-design-system.md
│   │   ├── 06-quy-uoc-code.md
│   │   ├── 07-seo-hieu-nang-a11y.md
│   │   ├── 08-bao-mat-phap-ly.md
│   │   └── 09-khong-duoc-lam-va-bai-hoc.md
│   └── workflows/                 # quy trình từng giai đoạn (Antigravity Workflows, gọi bằng /)
│       ├── 00-khoi-tao-du-an.md
│       ├── 01-nen-tang.md
│       ├── 02-catalog.md
│       ├── 03-trang-quan-tri.md
│       ├── 04-giao-dien-cua-hang.md
│       ├── 05-noi-dung-seo-phap-ly.md
│       ├── 06-ban-hang-mo-rong.md
│       ├── 07-kiem-tra-chat-luong.md
│       ├── 08-dong-goi-trien-khai.md
│       └── them-tinh-nang.md
└── .claude/commands/workflow.md   # lệnh /workflow <tên> cho Claude Code
```

## Cách dùng

### 1. Tạo thư mục dự án mới

```bash
git clone <url-repo-nay> ten-du-an
cd ten-du-an
rm -rf .git && git init      # bắt đầu lịch sử git riêng cho dự án của bạn
```

Đọc [TUY-BIEN.md](TUY-BIEN.md) và sửa các chỗ đánh dấu **[TÙY BIẾN]** cho cửa hàng của bạn. Commit lại trước khi để AI scaffold Laravel (xem bài học #1 trong rule 09).

### 2a. Google Antigravity

1. **File → Open Folder** → chọn thư mục dự án. Antigravity tự nạp `.agent/rules/` (kiểm tra trong **Customizations → Rules**).
2. Trong khung Agent, gõ `/` để chọn workflow, bắt đầu bằng `/00-khoi-tao-du-an`.
3. Duyệt kế hoạch (Implementation Plan) agent đưa ra trước khi cho chạy. Nên để chế độ duyệt lệnh terminal ở mức "Request review" cho các lệnh cài đặt.
4. Xong mỗi giai đoạn, chạy `/07-kiem-tra-chat-luong`, rồi commit.

### 2b. Claude Code

Mở thư mục, Claude Code tự đọc `CLAUDE.md`. Chạy từng giai đoạn:

```
/workflow 00-khoi-tao-du-an
/workflow 01-nen-tang
...
```

### 2c. Cursor / Codex / agent khác

Các agent này đọc `AGENTS.md`. Mở chat và gõ: *"Đọc AGENTS.md, rồi thực hiện `.agent/workflows/00-khoi-tao-du-an.md`."*

## Prompt khởi động gợi ý

Dán vào chat agent ở lần đầu:

```text
Bạn là lập trình viên Laravel senior. Hãy đọc AGENTS.md và toàn bộ .agent/rules/ trước.
Tóm tắt lại cho tôi trong 10 gạch đầu dòng: mục tiêu kinh doanh, stack, ràng buộc hosting,
và 5 quy tắc quan trọng nhất. Liệt kê những chỗ [TÙY BIẾN] mà tôi chưa sửa.
Chưa viết code. Sau khi tôi xác nhận, chạy workflow 00-khoi-tao-du-an.
```

## Thứ tự xây dựng

| # | Workflow | Kết quả |
|---|---|---|
| 0 | `00-khoi-tao-du-an` | Project Laravel chạy được, đủ package, `.env` chuẩn hosting |
| 1 | `01-nen-tang` | Settings, helper, design tokens, layout, nút Zalo/Hotline + tracking, trang lỗi |
| 2 | `02-catalog` | Danh mục, thương hiệu, sản phẩm, thông số có cấu trúc, ảnh WebP, dữ liệu mẫu |
| 3 | `03-trang-quan-tri` | Filament: sản phẩm, bảng giá, cài đặt website, dashboard lượt liên hệ |
| 4 | `04-giao-dien-cua-hang` | Trang chủ, danh mục + bộ lọc, chi tiết sản phẩm, thương hiệu, tìm kiếm |
| 5 | `05-noi-dung-seo-phap-ly` | Tin tức, trang chính sách, sitemap, JSON-LD, cookie consent, cache |
| 6 | `06-ban-hang-mo-rong` | So sánh, báo giá RFQ, giỏ hàng, checkout, VNPay/MoMo/VietQR, vận chuyển, cho thuê, bảo hành |
| 7 | `07-kiem-tra-chat-luong` | Test, phân tích tĩnh, quét vi phạm quy tắc, kiểm tra giao diện |
| 8 | `08-dong-goi-trien-khai` | `release.zip` + tài liệu triển khai lên hosting Việt Nam |

Mẹo: mỗi giai đoạn nên làm trong **một cuộc hội thoại mới** để agent không bị quá tải ngữ cảnh — bộ rules đảm bảo agent vẫn nắm đủ quy tắc.

## Lưu ý

- Bộ prompt **không** chứa mã nguồn website, dữ liệu sản phẩm, logo hay thông tin máy chủ.
- Thông số kỹ thuật trong ví dụ chỉ minh họa định dạng; luôn lấy thông số thật từ datasheet của hãng.
- Nội dung pháp lý (chính sách, điều khoản) do AI dựng khung cần được chủ doanh nghiệp rà soát.

## Giấy phép

[MIT](LICENSE) — tự do sử dụng, chỉnh sửa, chia sẻ.
