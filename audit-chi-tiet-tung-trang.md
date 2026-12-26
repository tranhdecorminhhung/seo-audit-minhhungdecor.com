# Audit SEO chi tiết từng trang – minhhungdecor.com

- **Trạng thái:** hoàn tất (audit chỉ đọc, chưa sửa gì trên website)
- **Ngày kiểm tra:** 26/12/2026
- **Phạm vi:** 44 địa chỉ (URL) gồm trang chủ, trang thương hiệu, danh mục, trang dịch vụ, sản phẩm và bài blog. Đây là các trang có lượt hiển thị trên Google hoặc có rủi ro mà em thấy trong Search Console. Chưa phải toàn bộ website.
- **Nguồn dữ liệu:**
  - Kiểm tra từng trang bằng công cụ đọc trang từ bên ngoài (AI SEO Crew `check_page_seo`, ngày 26/12/2026): mã phản hồi, robots, noindex, canonical, tiêu đề, mô tả, H1, schema, ảnh thiếu alt, Open Graph.
  - Số liệu Search Console: 90 ngày (lấy ngày 9/12) và theo ngày từ 1–15/12 (lấy ngày 15/12), qua Supermetrics.
  - PageSpeed Insights ngày 9/12.
- **Giới hạn:**
  - Supermetrics hết hạn dùng thử ngày 20/12, nên số liệu Search Console không cập nhật sau ngày 15/12.
  - Môi trường này không tải trực tiếp được website, nên em chưa đọc toàn văn nội dung, chưa xem nội dung robots.txt và sitemap, chưa đếm link nội bộ.
  - Tiêu đề và mô tả của nhiều trang đã được sửa sau đợt lấy số liệu 90 ngày, nên CTR trong bảng là của **phiên bản cũ**.

> Quy ước: **Sự thật** = công cụ đo được. **Nhận định** = em suy ra từ số liệu, cần anh/chị xác nhận.

---

## 1. Lỗi chung toàn website

| # | Vấn đề | Bằng chứng | Mức độ | Cách sửa |
|---|---|---|---|---|
| S1 | **Công cụ ngoài không tìm thấy sitemap** | Cả 44 trang đều báo "No sitemap found ở /sitemap.xml hoặc trong robots.txt". Ngày 9/12, `/sitemap.xml` chuyển hướng sang `/sitemap_index.xml` (mã 200). | Quan trọng | Thêm dòng `Sitemap: https://minhhungdecor.com/sitemap_index.xml` vào robots.txt. Kiểm tra báo cáo **Sơ đồ trang web** trong Search Console đã nộp đúng file này chưa. *Nhận định: nhiều khả năng robots.txt chưa có dòng Sitemap.* |
| S2 | **8 ảnh thiếu alt trên mọi trang** | Trang nào cũng có đúng 8 ảnh thiếu alt. Riêng `/danh-muc-tranh-minh-hung/` thiếu 13/17. | Nhỏ, sửa một lần là hết | Đây là ảnh nằm trong header/footer (logo, icon Zalo, điện thoại, mạng xã hội…). Sửa một lần trong theme: ảnh trang trí để `alt=""`, logo để `alt="Minh Hưng Decor"`. |
| S3 | **Tốc độ trên máy tính** | PageSpeed ngày 9/12: điểm máy tính 81, mức đo trên người dùng thật **SLOW** (FCP chậm). Điểm di động 98. Thời gian chặn (TBT) 370 ms, chạy JavaScript 450 ms. | Quan trọng | Bật cache toàn trang + CDN. Giảm JavaScript của page builder và slider. Hoãn tải script chat/Zalo cho tới khi người xem tương tác. |
| S4 | **Bài blog khai schema chưa đúng loại** | Hầu hết bài chỉ có `WebPage` + `Person`. Chỉ `/tranh-treo-tuong-loai-nao-tot/` và `/tranh-treo-tuong-gia-re/` có `BlogPosting`. | Nhỏ | Đặt toàn bộ bài viết là `BlogPosting` hoặc `Article`, có `author`, `datePublished`, `dateModified` khớp với nội dung hiển thị. Rank Math/Yoast có sẵn tùy chọn này cho loại "Bài viết". |
| S5 | **Mô tả meta là câu mở bài, không phải tóm tắt** | Ví dụ "Ngày nay, khi chất lượng cuộc sống…" (bài -2), "Trong thời đại đề cao sự tinh gọn…" (canvas đơn sắc), "Chọn tranh treo tường theo phong thủy không chỉ mang đến…" (theo mệnh). | Trung bình | Viết lại theo mẫu: điều người đọc nhận được + điểm khác biệt + lời mời hành động, dài 140–160 ký tự. |
| S6 | **Lỗi trình bày trong mô tả meta** | `/cach-chon-kich-thuoc-tranh-theo-ti-le-sofa/` có cả chữ **"Meta description:"** trong mô tả. Hai bài "5 cách…" bị cắt giữa câu. | Quan trọng (dễ sửa) | Sửa ngay. Xem từng trang ở mục 3. |
| S7 | **Nội dung có mốc thời gian sắp cũ** | `/xuong-tranh-son-dau-cao-cap/` ghi "phong thủy **Tết Bính Ngọ 2026**" (Tết 2026 đã qua; Tết 2027 là Đinh Mùi). Bài `10-kieu-tranh-treo-tuong-gay-bao-nam-2026` sẽ cũ sau ngày 1/1/2027. | Trung bình | Cập nhật sang 2027 hoặc bỏ năm khỏi tiêu đề và URL (khi đổi URL thì chuyển hướng 301). |
| S8 | **Giọng giật tít, "cảnh báo"** | H1 "[Cảnh Báo] 9 Đại Kỵ… Cần Tránh Gấp", mô tả "CẦN TRÁNH GẤP… ảnh hưởng sức khỏe". "Chỉ Có Tại Minh Hưng Decor". | Trung bình (độ tin cậy) | Dùng giọng tư vấn. Không khẳng định phong thủy ảnh hưởng tới sức khỏe. Bỏ các câu "chỉ có tại" không chứng minh được. |
| S9 | **Link nội bộ trỏ vào URL đã chuyển hướng** | `/tranh-treo-quan-ca-phe/` → `/trang-tri-quan-ca-phe-dep-voi-tranh-treo-tuong/`. `/tranh-treo-phong-khach/` → `/danh-muc/tranh-treo-phong-khach/`. `/mua-tranh-treo-tuong-o-dau-uy-tin-tai-tp-hcm/` → bản `-2`. | Nhỏ | Sửa link trong menu và bài viết trỏ thẳng tới URL cuối. Trong công cụ theo dõi thứ hạng, đổi URL theo dõi sang URL mới. |

**Phần đang tốt** (đo trên cả 44 trang): đều trả mã 200, không trang nào bị noindex, canonical trỏ về chính trang, Googlebot/Bingbot/OAI-SearchBot/PerplexityBot đều được phép đọc, nội dung có sẵn trong HTML (1.500–5.200 chữ), có Open Graph, mỗi trang đúng 1 H1 (trừ một trang, xem bên dưới).

---

## 2. Các nhóm trang đang tranh nhau cùng một từ khóa

| Nhóm từ khóa | Các trang đang tranh nhau | Đề xuất trang chính | Việc làm |
|---|---|---|---|
| **tranh canvas** | `/tranh-canvas-treo-tuong/` (trang dịch vụ, vị trí khoảng 10), `/danh-muc/tranh-canvas-treo-tuong/` (danh mục), trang chủ, `/tranh-canvas-la-gi/`, `/tranh-canvas-don-sac-xu-huong-toi-gian/` | `/tranh-canvas-treo-tuong/` cho từ khóa mua và đặt in; danh mục cho "mẫu tranh canvas" | Ở đoạn đầu trang danh mục, đặt link "Đặt in canvas theo yêu cầu" về trang dịch vụ. Các bài blog link về trang dịch vụ bằng chữ neo "tranh canvas treo tường". |
| **tranh sơn dầu** | `/danh-muc/tranh-son-dau/` (vị trí 8–11), `/xuong-tranh-son-dau-cao-cap/`, `/tranh-son-dau-gia-re-chi-1-trieu-dong/`, các trang sản phẩm std002, tsd199 | Danh mục | Gộp `/xuong-tranh-son-dau-cao-cap/` vào danh mục (chuyển hướng 301), hoặc đổi bài này sang chủ đề riêng như "quy trình vẽ tranh sơn dầu tại xưởng". |
| **tranh tráng gương** | `/tranh-trang-guong-tphcm/` (vị trí 3–5), `/danh-muc/mau-tranh-trang-guong/`, `/tranh-trang-guong-cao-cap-gia-kho-si-le-toan-quo/`, `/tranh-trang-guong-la-gi-uu-diem-cach-phoi/`, `/canh-bao-dung-mua-…/`, trang chủ | `/tranh-trang-guong-tphcm/` | Bài "giá kho sỉ lẻ" nên nhắm riêng khách sỉ/đại lý, hoặc gộp vào trang chính. Bài "là gì" và "cảnh báo" giữ làm bài thông tin, có link về trang chính. |
| **mua tranh treo tường ở đâu uy tín** | `/mua-tranh-treo-tuong-o-dau-uy-tin-tai-tp-hcm-2/`, `/nen-mua-tranh-treo-tuong-o-dau-uy-tin-mau-ma-da/`, `/minh-hung-decor-diem-den-cho-nguoi-yeu-tranh/`, `/chon-minh-hung-decor-khi-mua-tranh-treo-tuong/`, `/tranh-treo-tuong-minh-hung-decor-ton-vinh-khong-gian-song-cua-ban/` | **Một** bài duy nhất | Có 4–5 bài tự giới thiệu cùng một ý. Ngày 12/12, các bài này lần lượt hiện lên khi tìm "minh hưng decor", thay cho trang chủ. Gộp thành 1 bài, các bài còn lại chuyển hướng 301 về đó hoặc về `/gioi-thieu-minh-hung-decor/`. |
| **tranh treo tường loại nào tốt / so sánh** | `/tranh-treo-tuong-loai-nao-tot/` (vị trí 25–97), `/so-sanh-cac-dong-tranh-treo-tuong-pho-bien/` | Giữ 1 bài | Gộp phần so sánh canvas/sơn dầu/tráng gương vào bài "loại nào tốt" (6 chất liệu), rồi chuyển hướng 301. |

---

## 3. Chi tiết từng trang

Số liệu Search Console là 90 ngày tính đến khoảng 8/12. "Tiêu đề", "Mô tả", "H1" là nội dung đang chạy trên trang ngày 26/12.

### 3.1 Trang chủ và trang thương hiệu

**`/` – Trang chủ** · 607 click · 30.004 lượt hiển thị · CTR 2,0% · vị trí 7,9
- Tiêu đề (40 ký tự): "Tranh treo tường TPHCM | Minh Hưng Decor" ✅
- Mô tả (152 ký tự) ✅ · H1 "Tranh treo tường TPHCM – Minh Hưng Decor" ✅
- Schema: Place, HomeGoodsStore, Organization, WebSite, WebPage ✅ · 8/61 ảnh thiếu alt (lỗi S2)
- Việc nên làm:
  - Kiểm tra trong `HomeGoodsStore` đã có `address`, `telephone`, `openingHours`, `geo`, `sameAs` (Facebook, Zalo OA, Google Maps) và khớp với Google Business Profile chưa.
  - Từ khóa "tranh treo tường" đang ở vị trí 2,5–6 nhưng CTR chỉ khoảng 1%. Thử dùng tiêu đề "Tranh Treo Tường TPHCM – Mua Tại Xưởng | Minh Hưng Decor".

**`/gioi-thieu-minh-hung-decor/`** · tiêu đề 26 ký tự, mô tả 147 ✅, H1 ✅
- Tiêu đề hơi ngắn. Đề xuất: "Giới Thiệu Minh Hưng Decor – Xưởng Tranh Treo Tường TPHCM".
- Nên có: ảnh thật của xưởng, năm thành lập, địa chỉ, đội ngũ. Đây là trang dùng làm bằng chứng cho độ tin cậy (E-E-A-T).

**`/ho-so-nang-luc/`** · **tiêu đề chỉ 14 ký tự** ("Hồ sơ năng lực")
- Mô tả có số liệu cụ thể (xưởng 250 m², máy in UV khổ 3,2 m), rất tốt.
- Đề xuất tiêu đề: "Hồ Sơ Năng Lực Minh Hưng Decor – Xưởng In Tranh 250 m² TPHCM".
- Ngày 12/12 trang này hiện ở vị trí 59 cho từ khóa thương hiệu. Bình thường, không cần lo.

**`/cua-hang/`** · tiêu đề 54, mô tả 149 ✅, H1 "Mẫu Tranh Treo Tường Đẹp"
- Ổn. Con số "Hơn 6.000 mẫu" cần đúng với thực tế.

**`/danh-muc-tranh-minh-hung/`** · tiêu đề 66 ký tự (dài) · **13/17 ảnh thiếu alt**
- Rút tiêu đề còn khoảng 55 ký tự: "Danh Mục Tranh Treo Tường: Canvas, Tráng Gương, Sơn Dầu".
- Thêm alt cho ảnh của từng danh mục, ví dụ alt="Tranh canvas treo tường".

**`/minh-hung-decor-diem-den-cho-nguoi-yeu-tranh/`**, **`/mua-tranh-treo-tuong-o-dau-uy-tin-tai-tp-hcm-2/`**, **`/nen-mua-tranh-treo-tuong-o-dau-uy-tin-mau-ma-da/`**
- Thuộc nhóm bài tự giới thiệu đang trùng nhau (mục 2). Gộp lại.
- Mô tả của bài -2 là câu mở bài chung chung (lỗi S5).
- Tiêu đề bài "Nên mua…" có dấu cách thừa trước dấu "?".

### 3.2 Danh mục sản phẩm

**`/danh-muc/tranh-son-dau/`** · 114 click · 10.828 lượt hiển thị · CTR 1,1% · vị trí 8,7
- Tiêu đề mới (59 ký tự) "Tranh Sơn Dầu Vẽ Tay Đẹp, Giá Xưởng TPHCM | Minh Hưng Decor" ✅
- Mô tả (158 ký tự) có địa chỉ xưởng 170 Phạm Phú Thứ ✅
- H1 trùng hệt tiêu đề, kể cả phần "| Minh Hưng Decor". Nên đổi H1 thành "Tranh sơn dầu vẽ tay" cho tự nhiên.
- Schema CollectionPage + BreadcrumbList ✅
- Theo dõi CTR 3–4 tuần sau khi đổi tiêu đề. Từ 8/12 đến 14/12, vị trí từ khóa "tranh sơn dầu" dao động trong khoảng 8–11,6.

**`/danh-muc/tranh-canvas-treo-tuong/`** · tiêu đề 50, mô tả 144 ✅, H1 "Tranh canvas treo tường"
- Đang tranh từ khóa với `/tranh-canvas-treo-tuong/` (mục 2). Nên để trang này nhắm "mẫu tranh canvas" và có link sang trang dịch vụ.

**`/danh-muc/mau-tranh-trang-guong/`** · tiêu đề 52 ✅ · **mô tả 180 ký tự (dài)** · H1 "Mẫu tranh tráng gương"
- Rút mô tả xuống khoảng 155 ký tự.
- Tiêu đề viết "tại Tranh Minh Hưng", khác với tên dùng ở mọi nơi khác ("Minh Hưng Decor"). Nên thống nhất.

**`/danh-muc/tranh-treo-phong-khach/`** · tiêu đề 63, mô tả 144 ✅, H1 ✅
- Trang này đã có rồi. Đây là trang chính cho "tranh treo tường phòng khách", từ khóa đang ở vị trí khoảng 22 với 1.595 lượt hiển thị.
- Nên thêm đoạn hướng dẫn chọn kích thước theo sofa. Link sang bài `/cach-chon-kich-thuoc-tranh-theo-ti-le-sofa/` và ngược lại.

**`/danh-muc/tranh-canvas-treo-tuong/tranh-canvas-theo-phong-cach/`** · **không có H1** · **mô tả 28 ký tự**
- Thêm H1 "Tranh canvas theo phong cách nội thất".
- Viết mô tả khoảng 150 ký tự và đoạn giới thiệu 150–300 chữ.

**`/danh-muc/…/tranh-nhat-ban/`** · **tiêu đề 14, mô tả 14 ký tự** ("Tranh Nhật Bản")
- Đề xuất tiêu đề "Tranh Canvas Phong Cách Nhật Bản Treo Tường | Minh Hưng Decor".
- Viết mô tả và đoạn giới thiệu.
- Các danh mục con khác dùng cùng mẫu này (Tranh Tối Giản, Tranh Cô Gái Nghệ Thuật, Tranh Chủ Đề Khác…). Ngày 9/12, Search Console cũng cho thấy tiêu đề và mô tả của chúng chỉ là tên danh mục. Nên sửa đồng loạt.

### 3.3 Trang dịch vụ và trang đích

**`/tranh-trang-guong-tphcm/`** · 228 click · 10.682 lượt hiển thị · CTR 2,1% · vị trí 7,4
- Tiêu đề (56) "Tranh tráng gương đẹp, in theo yêu cầu | Minh Hưng Decor" ✅
- Mô tả (150) có cấu tạo và giá tham khảo ✅
- H1 "Tranh tráng gương TPHCM đẹp, đúng kích thước…" ✅
- Từ khóa "tranh tráng gương tphcm" ở vị trí 2,5–3,8. Giữ ổn định, không cần sửa lớn.
- Nên ghi rõ khu vực giao và lắp tại các quận trong cùng trang này. Không tạo trang riêng cho từng quận.

**`/tranh-canvas-treo-tuong/`** · 87 click · 8.178 lượt hiển thị · CTR 1,1% · vị trí 12,8
- **Tiêu đề 72 ký tự, dài quá 60.** Rút xuống, ví dụ "Tranh Canvas Treo Tường – In Theo Yêu Cầu, Giá Xưởng TPHCM" (58).
- H1 ✅. Schema Service + FAQPage + BreadcrumbList ✅. FAQPage hiện ít khi được Google hiển thị thành kết quả nổi bật, nhưng để vẫn không sao.

**`/tranh-dong-luc-van-phong/`** · 93 click · 12.857 lượt hiển thị · CTR 0,7% · vị trí 8,2
- Tiêu đề mới (56) "Tranh Động Lực Văn Phòng – Địa Chỉ Bán, Đặt In tại TPHCM" ✅. Mô tả (151) ✅
- Dữ liệu ngày 14/12: 28 lượt hiển thị, vị trí 6,2, tăng so với trước. Tiếp tục theo dõi.

**`/in-tranh-theo-yeu-cau-tai-tphcm/`** · 200 click · 7.530 lượt hiển thị · CTR 2,7% · vị trí 7,9
- Tiêu đề (48), mô tả (155), H1 đều ✅. Không cần sửa.

**`/dich-vu-thi-cong-tranh-treo-tuong-tron-goi-dep/`** · 81 click · 968 lượt hiển thị · **CTR 8,4%**
- Tiêu đề, mô tả, H1 ✅. Trang có tỷ lệ chuyển đổi tốt. Nên thêm ảnh công trình thật kèm kích thước tường.

**`/trang-tri-quan-ca-phe-dep-voi-tranh-treo-tuong/`** (URL cũ `/tranh-treo-quan-ca-phe/` chuyển hướng 301 về đây)
- Tiêu đề (60), mô tả (156) có giá "từ 240.000đ" và địa chỉ xem tranh tại Tân Bình ✅
- Đổi URL theo dõi trong công cụ rank tracker. Sửa link nội bộ còn trỏ về URL cũ.

### 3.4 Trang sản phẩm

**`/san-pham/tranh-son-dau-phong-canh-son-thuy-std002/`** · **tiêu đề 70 ký tự, mô tả chỉ 40 ký tự**
- Trang vẫn trả 200, không noindex, canonical đúng, có schema Product.
- **Sự thật:** từ 1–7/12, trang này có 32–57 lượt hiển thị mỗi ngày cho "tranh sơn dầu". Từ 8/12 gần như biến mất.
- **Nhận định:** Google đã chọn trang danh mục thay cho trang sản phẩm. Đây không phải lỗi kỹ thuật.
- Việc nên làm: viết mô tả khoảng 150 ký tự (chất liệu, kích thước, vẽ tay, giá), rút tiêu đề còn ≤ 60 ký tự. Kiểm tra bằng công cụ Kiểm tra URL trong Search Console.

**`/san-pham/tranh-trang-guong-pha-le-ft121030/`** · tiêu đề 63, mô tả 148, schema ProductGroup ✅
- ⚠️ **Mô tả viết sai sự thật:** "Tranh tráng gương… in… trên chất liệu **vải canvas**". Tráng gương và canvas là hai chất liệu khác nhau.
- Câu này có vẻ là mẫu mô tả dùng chung. Rà lại tất cả sản phẩm tráng gương đang dùng câu này, vì thông tin sai về sản phẩm làm giảm độ tin cậy với cả khách lẫn Google.

### 3.5 Bài blog

| Trang | 90 ngày (click / hiển thị / CTR / vị trí) | Phát hiện | Việc làm |
|---|---|---|---|
| `/top-8-mau-tranh-phong-thuy-hop-tuoi-mui/` | 281 / 7.099 / 4,0% / 7,2 | Tiêu đề 52, mô tả 148, H1 ✅ | Giữ. Thêm link tới sản phẩm được gợi ý trong bài. |
| `/5-cach-treo-tranh-khong-can-khoan-tuong-tien-loi/` | 275 / 5.925 / 4,6% / 7,1 | Tiêu đề 60 ✅. **Mô tả bị cắt giữa câu** ("…nền tường để") | Viết lại mô tả cho trọn ý. |
| `/treo-tranh-bao-nhieu-la-dep-chieu-cao/` | 211 / 7.758 / 2,7% / 5,5 | Tiêu đề 57, mô tả 140 ✅. H1 rất dài (khoảng 95 ký tự) | Rút H1 còn khoảng 60 ký tự. |
| `/canh-bao-dung-mua-tranh-trang-guong-neu-ban-chua/` | 200 / 4.469 / 4,5% / 8,4 | Tiêu đề 65 (dài). Mô tả giật tít ("Dừng lại!") | Rút tiêu đề. Chuyển sang giọng tư vấn (lỗi S8). |
| `/canh-bao-9-dai-ky-khi-treo-tranh-phong-thuy/` | 157 / 6.138 / 2,6% / 7,9 | Mô tả 160 viết hoa "CẦN TRÁNH GẤP", nói phong thủy ảnh hưởng **sức khỏe** | Bỏ chữ in hoa và câu khẳng định về sức khỏe. |
| `/treo-tranh-theo-menh-goi-y-mau-tranh-hop-menh/` | 151 / 9.111 / 1,7% / 10,1 | Tiêu đề mới 54 ✅. **Mô tả là câu mở bài** | Đề xuất mô tả: "Mệnh Kim, Mộc, Thủy, Hỏa, Thổ nên treo tranh gì? Gợi ý mẫu tranh hợp mệnh cho phòng khách, phòng ngủ, phòng bếp, cầu thang và những điều cần tránh." |
| `/top-9-mau-tranh-phong-thuy-tuoi-dau-thu-hut/` | 127 / 3.519 / 3,6% / 7,3 | Tiêu đề 54, mô tả 155 ✅. H1 dài | Rút H1. |
| `/top-9-mau-tranh-phong-thuy-binh-an-giup-gia-dao/` | 110 / 5.975 / 1,8% / 9,3 | Tiêu đề 65 (dài) | Rút còn khoảng 55: "9 Mẫu Tranh Phong Thủy Bình An Cho Gia Đạo An Yên". |
| `/5-cach-treo-tranh-dung-chuan-giup-can-phong-rong/` | 87 / 5.160 / 1,7% / 8,6 | Tiêu đề 63. Mô tả bắt đầu bằng "Trả lời nhanh:" và bị cắt | Nên giữ phần "trả lời nhanh" trong thân bài (giúp Google trích dẫn), nhưng viết lại mô tả gọn trong 155 ký tự. |
| `/tranh-thuy-mac-la-mot-nghe-thuat-tinh-te/` | 87 / **18.742** / **0,5%** / 12,1 | Tiêu đề mới 57 ✅. Mô tả mới 149 ✅. **H1 vẫn là "Tranh thủy mặc là một nghệ thuật tinh tế"** | Đổi H1 cho khớp ý định tìm kiếm: "Tranh thủy mặc: ý nghĩa, mẫu đẹp và cách treo". Thêm thư viện mẫu tranh thật, link sang sản phẩm. |
| `/tranh-treo-tuong-loai-nao-tot/` | 79 / 5.428 / 1,5% / **25,6** | Tiêu đề 50, mô tả 111 (hơi ngắn), BlogPosting ✅. Nội dung 1.905 chữ, mỏng hơn các bài khác | Gộp với `/so-sanh-cac-dong-tranh-treo-tuong-pho-bien/` (mục 2). Thêm bảng so sánh giá và độ bền. |
| `/cach-chon-kich-thuoc-tranh-theo-ti-le-sofa/` | 74 / 2.628 / 2,8% / 6,0 | ⚠️ **Mô tả có chữ "Meta description:" lẫn vào** | Sửa ngay. Đề xuất: "Cách chọn kích thước tranh theo tỉ lệ sofa, giường, bàn ăn: bảng quy đổi chi tiết, ví dụ cho sofa 2m, 2m4, 3m và lỗi hay gặp khi chọn khổ tranh." (Kiểm tra lại các con số ví dụ cho khớp nội dung bài.) |
| `/bi-quyet-chon-tranh-treo-cau-thang-hop-phong/` | 72 / 2.467 / 2,9% / 11,7 | Tiêu đề 53 ✅. Mô tả nhắc "thước Lỗ Ban" | Ổn. Thêm ảnh cầu thang thật. |
| `/so-sanh-cac-dong-tranh-treo-tuong-pho-bien/` | — | Tiêu đề 54, mô tả 131 | Gộp vào bài "loại nào tốt". |
| `/tranh-canvas-la-gi/` | — | Tiêu đề 50, mô tả 145 ✅ | Giữ làm bài thông tin, link về `/tranh-canvas-treo-tuong/`. |
| `/tranh-canvas-don-sac-xu-huong-toi-gian/` | — | Mô tả là câu mở bài | Viết lại mô tả. |
| `/tranh-trang-guong-la-gi-uu-diem-cach-phoi/` | — | Tiêu đề 63, mô tả 123 là câu chung chung | Viết lại mô tả. Link về `/tranh-trang-guong-tphcm/`. |
| `/tranh-trang-guong-cao-cap-gia-kho-si-le-toan-quo/` | — | URL bị cắt chữ ("toan-quo") | Giữ URL (đổi sẽ mất tín hiệu). Đổi trọng tâm bài sang khách sỉ (mục 2). |
| `/xuong-tranh-son-dau-cao-cap/` | — | ⚠️ "Tết Bính Ngọ 2026" đã cũ. Trùng ý với danh mục sơn dầu | Cập nhật hoặc gộp (S7, mục 2). |
| `/tranh-son-dau-gia-re-chi-1-trieu-dong/` | — | Tiêu đề 64 có "Chỉ Có Tại…" | Bỏ "chỉ có tại". Giá "1 triệu" phải đúng với bảng giá thật. |
| `/tranh-treo-tuong-gia-re/` | — | Mô tả là câu mở bài | Viết lại mô tả, thêm khoảng giá cụ thể. |

---

## 4. Năm việc nên làm trước

1. **Sửa các lỗi mô tả và tiêu đề dễ thấy** (sửa trong 1 buổi):
   - chữ "Meta description:" ở bài kích thước sofa
   - mô tả bị cắt ở hai bài "5 cách…"
   - mô tả sai "vải canvas" ở sản phẩm tráng gương
   - tiêu đề 14 ký tự ở `/ho-so-nang-luc/` và các danh mục con
   - danh mục canvas theo phong cách chưa có H1
2. **Sitemap:** thêm dòng `Sitemap:` vào robots.txt, kiểm tra lại báo cáo Sơ đồ trang web trong Search Console (S1).
3. **Gộp các nhóm trang trùng nhau** (mục 2): làm trước nhóm "mua tranh treo tường ở đâu uy tín" (4–5 bài) và nhóm "loại nào tốt / so sánh". Mỗi lần gộp làm từng nhóm một, dùng chuyển hướng 301.
4. **Tốc độ máy tính** (S3): bật cache, giảm JavaScript.
5. **Làm lại nội dung danh mục con:** tiêu đề, mô tả, H1 và đoạn giới thiệu riêng cho các danh mục canvas theo phong cách và chủ đề. Viết lại mô tả các bài đang dùng câu mở bài (S5).

**Lưu ý thời điểm:** nên sửa xong mục 1–2 trước. Các việc gộp và chuyển hướng (mục 3) nên làm sau khi bản cập nhật lõi tháng 12 của Google chạy xong, để dễ so sánh trước và sau.

## 5. Chưa kiểm tra được / cần anh/chị xác nhận
- Nội dung robots.txt và danh sách URL trong sitemap (môi trường này không tải được website).
- Link nội bộ, trang mồ côi (không có link nào trỏ tới), độ sâu click: cần chạy công cụ quét toàn website (ví dụ Screaming Frog) rồi gửi file kết quả.
- Backlink: công cụ Ahrefs không kết nối được.
- Google Business Profile: chưa có quyền truy cập.
- Số liệu Search Console sau ngày 15/12: Supermetrics hết hạn dùng thử.
- Độ chính xác của các con số trên trang (giá, số mẫu, diện tích xưởng): anh/chị xác nhận.
