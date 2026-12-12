# Thiệp hồng trao tay

Website mẫu tạo thiệp cưới online, chạy hoàn toàn bằng HTML/CSS/JavaScript thuần.

## Chạy thử
1. Giải nén thư mục.
2. Mở `index.html` bằng Chrome, Edge hoặc Firefox.
3. Bấm **Tạo thiệp miễn phí** để thử trình tạo thiệp.

## Đưa lên tên miền miễn phí
### GitHub Pages
1. Tạo tài khoản tại https://github.com/
2. Tạo repository mới, ví dụ `thiephongtraotay`.
3. Upload `index.html` lên thư mục gốc repository.
4. Vào Settings → Pages → Deploy from a branch → chọn `main` và `/root`.
5. GitHub cấp địa chỉ dạng `https://ten-tai-khoan.github.io/thiephongtraotay/`.

### Netlify
1. Truy cập https://www.netlify.com/
2. Kéo thả thư mục website vào khu vực deploy thủ công.
3. Netlify cấp tên miền miễn phí dạng `ten-du-an.netlify.app`.

## Những gì bản demo đã làm được
- Trang chủ responsive, phong cách hồng pastel hiện đại.
- Thư viện 3 mẫu thiệp và 3 bảng màu.
- Trình tạo thiệp: tên cô dâu/chú rể, ngày giờ, địa điểm, lời mời.
- Chọn font chữ, màu thiệp, tải ảnh cưới xem trước.
- Xem trước trực tiếp, lưu bản nháp bằng localStorage.
- Sao chép nội dung lời mời và xuất thiệp PNG.
- Các khu vực giới thiệu tính năng, hướng dẫn và FAQ.

## Giới hạn quan trọng
Đây là **bản frontend demo**, chưa phải nền tảng nhiều người dùng hoàn chỉnh:
- Bản nháp chỉ lưu trong trình duyệt hiện tại.
- Chưa có tài khoản, đăng nhập, trang quản trị hay lưu thiệp trên máy chủ.
- RSVP chưa gửi dữ liệu về chủ thiệp.
- Chưa tạo URL thiệp riêng có thể truy cập công khai, QR thực, thanh toán hoặc quản lý khách mời.
- Ảnh mẫu và Google Fonts cần internet.

Muốn vận hành thực tế, cần bổ sung backend/cơ sở dữ liệu (ví dụ Supabase hoặc Firebase), xác thực chủ tài khoản, lưu ảnh, đường dẫn thiệp riêng và bảng quản lý RSVP. Không đưa thông tin bí mật hoặc khóa quản trị vào JavaScript chạy trên trình duyệt.
