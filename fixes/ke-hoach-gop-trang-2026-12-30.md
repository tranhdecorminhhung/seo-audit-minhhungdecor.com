# Kế hoạch gộp các trang tranh nhau từ khóa (anh duyệt ngày 30/12/2026, làm lần lượt từ nhóm 1 đến 5)

Cách làm chung:
- Không xóa bài nào. Bài bị gộp vẫn giữ nguyên trong WordPress. Thêm chuyển hướng 301 trong Rank Math (bảng `wp2s_rank_math_redirections`, cùng định dạng các dòng 389–393 đã có), sau đó loại bài đó khỏi sitemap.
- Khôi phục: xóa dòng chuyển hướng (hoặc đặt status=inactive) và bỏ loại trừ khỏi sitemap.

| Nhóm | Trang giữ lại | Việc làm |
|---|---|---|
| 1. tranh canvas | `/tranh-canvas-treo-tuong/` (từ khóa mua, đặt in) và `/danh-muc/tranh-canvas-treo-tuong/` (từ khóa mẫu) | **Không gộp**, vì hai trang phục vụ hai ý định tìm kiếm khác nhau. Thêm 1 câu có link "đặt in tranh canvas theo yêu cầu" ở đầu mô tả danh mục (term 5389), trỏ về trang dịch vụ. |
| 2. tranh sơn dầu | `/danh-muc/tranh-son-dau/` | 301 `/xuong-tranh-son-dau-cao-cap/` (75382) → danh mục. Gỡ mục menu 80668 "Xưởng tranh sơn dầu cao cấp", vì danh mục sơn dầu đã có sẵn trên menu. |
| 3. tranh tráng gương | `/tranh-trang-guong-tphcm/` | 301 `/tranh-trang-guong-cao-cap-gia-kho-si-le-toan-quo/` → `/tranh-trang-guong-tphcm/`. Bài "là gì" và bài "cảnh báo" giữ làm bài thông tin. |
| 4. mua tranh ở đâu uy tín | `/mua-tranh-treo-tuong-o-dau-uy-tin-tai-tp-hcm-2/` (67220) | 301 các bài `/nen-mua-tranh-treo-tuong-o-dau-uy-tin-mau-ma-da/` (70882), `/minh-hung-decor-diem-den-cho-nguoi-yeu-tranh/`, `/chon-minh-hung-decor-khi-mua-tranh-treo-tuong/`, `/tranh-treo-tuong-minh-hung-decor-ton-vinh-khong-gian-song-cua-ban/` → bản -2. |
| 5. loại nào tốt / so sánh | `/tranh-treo-tuong-loai-nao-tot/` (7814, đã so sánh 6 chất liệu) | 301 `/so-sanh-cac-dong-tranh-treo-tuong-pho-bien/` → 7814. |

Sau khi chuyển hướng: sửa link nội bộ đang trỏ vào các bài đã chuyển hướng, rồi xóa cache.

Trạng thái 30/12, 00:50 UTC: WPVibe đã hết lượt trong ngày, khoảng 06:40 UTC mới có lượt lại. Chưa sửa gì trên website.
