# Landing-Page-khoa-hoc — Skill Chuyên Thiết Kế Landing Page Khóa Học (v2.0)

Skill chuyên biệt được nhân bản từ [`Landing-Page-UI-UX-Agent-Nam-Nguyen`](https://github.com/dinhnamnet-agent/Landing-Page-UI-UX-Agent-Nam-Nguyen) và tối ưu dành riêng cho **khóa học, workshop, chương trình huấn luyện doanh nghiệp**.

## Cách Sử Dụng Cực Nhanh (Chỉ Cần Đưa Vào 1 Link Khóa Học)

Mỗi khi có khóa học mới, chỉ cần đưa vào **1 Link tài liệu khóa học** (Google Docs, Notion, PDF, Website...) và gọi Skill **`Landing-Page-khoa-hoc`**:

```text
/Landing-Page-khoa-hoc
Thiết kế trọn bộ Landing Page + Mini CRM cho khóa học mới tại link sau:
- Link khóa học: [Dán link Google Docs / Notion / Website tại đây]
- (Tùy chọn) Link Brand Guideline: [Bỏ trống sẽ dùng mặc định Nguyễn Đình Nam - AI Marketing]
- (Tùy chọn) Tài khoản thanh toán: [Bỏ trống sẽ dùng mặc định ACB 51982139 - NGUYEN DINH NAM]
```

AI Agent sẽ tự động tạo đầy đủ:
- **Hero nền tối Gradient + WebGL `Vanta.js Fog`** (3 slide, ít chữ, nhiều ảnh lớp học & 3D).
- **8 Section chuẩn chuyển đổi khóa học + 3 Banner CTA đan xen** có hiệu ứng Spotlight, 3D Parallax, nút chọn nhanh trượt mượt xuống Form.
- **Bộ 24 Icon đa sắc Flaticon cục bộ** (`assets/images/icons/`) + phông chữ **Be Vietnam Pro `400`** tự nhiên thoáng mắt.
- **GSAP v3.15.1 + 14 Hiệu ứng Motion.dev 60fps + 3 Ngôn ngữ (`VI` | `EN` | `中文`)**.
- **SEO chuyên khóa học (`Course`, `CourseInstance`, `Person`, `FAQPage`, `ImageGallery` JSON-LD, Feature Image `1200x630`, `robots.txt`, `sitemap.xml`, `llms.txt`) + SEO Hình ảnh (`WebP` + `<picture>` nhẹ hơn 42%)**.
- **Mini CRM + SePay VietQR** đóng gói sẵn để deploy 1 chạm lên **Vercel** (ra đủ Link Landing Page `/` & Link Mini CRM `/admin`).

## Tải & Cài Đặt Nhanh
- **Link Repo GitHub:** https://github.com/dinhnamnet-agent/Landing-Page-khoa-hoc
- **Tải trực tiếp tệp `.zip`:** https://github.com/dinhnamnet-agent/Landing-Page-khoa-hoc/archive/refs/heads/main.zip
- **Hướng dẫn chi tiết:** [`Guide.md`](./Guide.md)

```bash
git clone https://github.com/dinhnamnet-agent/Landing-Page-khoa-hoc.git
cd Landing-Page-khoa-hoc
node cli/index.js --ai antigravity   # Hoặc: claude | cursor | codex | windsurf | all
```

## Quy Tắc Tối Ưu Văn Bản Gọn & Pop-up Chi Tiết (Progressive Disclosure — v2.1)
- Luôn rút gọn văn bản hiển thị trực tiếp trên Website (chống "tường chữ"), giữ mỗi card súc tích (`Icon + Tiêu đề + 1 dòng tóm tắt + nút Xem chi tiết →`).
- Mọi thông tin chuyên sâu (4+ gạch đầu dòng học phần, 06 điểm nghẽn, quy trình chi tiết, hồ sơ giảng viên/đội ngũ, phạm vi gói dịch vụ, lưu ý minh bạch/NDA) được hiển thị gọn đẹp qua **Universal Detail Pop-up Modal** (hỗ trợ Light/Dark, 3 ngôn ngữ `VI`/`EN`/`中文`, Mobile `375px`, phím `ESC` & CTA trượt xuống Form).
- Xem hướng dẫn chuẩn tại: [`docs/CONCISE_COPY_AND_POPUP_UX.md`](./docs/CONCISE_COPY_AND_POPUP_UX.md)
