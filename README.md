# Thiệp hồng trao tay — phiên bản 2

## Chạy thử
Mở `index.html` bằng Chrome / Edge. Cần Internet để tải Google Fonts và thư viện xuất PNG.

## Có gì mới
- Thư viện 20 mẫu thiệp thiết kế riêng, không sao chép artwork của website khác.
- Tìm kiếm theo tên/phong cách; lọc phong cách, màu sắc; sắp xếp A–Z.
- Hai nhóm mẫu: điền nhanh và thiết kế tự do.
- Studio chỉnh sửa: tên, ngày, giờ, địa điểm, lời mời, font, cỡ chữ, màu chữ, màu nền, viền.
- Kéo thả các thành phần chữ trên canvas; thêm chữ, thêm họa tiết; chọn/xóa layer.
- Tải ảnh cưới vào bản thiết kế.
- Hiệu ứng mở phong bì, thiệp trượt lên và hoa/cánh hoa rơi.
- Lưu bản nháp trong localStorage của trình duyệt.
- Xuất thiệp PNG bằng html2canvas.

## Đưa lên GitHub Pages
Upload `index.html` vào thư mục gốc của repository, sau đó Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.

## Giới hạn bản frontend
- Bản nháp được lưu cục bộ trên trình duyệt, không đồng bộ nhiều thiết bị.
- Chưa có đăng nhập, database, link thiệp cá nhân, RSVP tập trung hoặc trang quản trị.
- Google Fonts và html2canvas được tải từ CDN nên cần internet.
- 20 mẫu là mẫu thiết kế CSS/typography nguyên bản để làm nền phát triển; chưa phải 20 bộ artwork minh họa cao cấp.
