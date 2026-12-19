# TCE Kids Learning

Tác giả / Author: Đoàn Thành Hưng — doanthanhhung.work1@gmail.com

## Tiếng Việt

### Sử dụng
Giải nén toàn bộ thư mục, mở `index.html` ở thư mục gốc. Ba ứng dụng HTML độc lập không cần cài thư viện. Khi chạy trên điện thoại, cần trình duyệt hoặc ứng dụng có hỗ trợ mở HTML cục bộ và truy cập các thư mục con. Dùng nút Quay lại của trình duyệt để về trang chủ.

### Cấu trúc và cập nhật
- `index.html`: trang chủ điều hướng.
- `thap-so/index.html`: Tháp số v0.11, nguyên bản.
- `on-tap-lop-1/index.html`: Ôn tập lớp 1 v0.2, nguyên bản.
- `photo-slide/index.html`: TCE Photo Slide v0.3.3, nguyên bản do tác giả cung cấp; giữ nguyên cả giao diện và logic.
- `.nojekyll`: phục vụ triển khai GitHub Pages tĩnh.

Khi có bản nâng cấp, sao lưu file cũ rồi đổi tên HTML mới thành `index.html` và thay đúng thư mục ứng dụng. Không đổi tên thư mục hoặc đường dẫn. Không cần sửa trang chủ. Ba ứng dụng hiện độc lập; module Tháp số luyện thêm nhúng trong Ôn tập lớp 1 không tự cập nhật theo ứng dụng Tháp số độc lập. Dùng lịch sử Git để khôi phục bản trước. Sao lưu nhận xét và ảnh riêng trước khi đổi trình duyệt, đường dẫn hoặc tên miền; dữ liệu cục bộ có thể không được chuyển theo.

### GitHub
Tạo repository riêng tư trước; tải nội dung bên trong thư mục này lên thư mục gốc của repository (bao gồm `.nojekyll`). Chỉ sau khi xác minh quyền phân phối tài liệu và ảnh bên thứ ba, nếu đủ điều kiện GitHub Pages, vào Settings > Pages > Deploy from a branch, chọn main và /(root), Save. Dùng URL Pages do GitHub cung cấp. Trang chủ sử dụng đường dẫn tương đối, phù hợp cả repository site lẫn tên miền riêng. Chưa có Service Worker/PWA; truy cập qua mạng không đảm bảo offline sau khi đóng trình duyệt. Bản giải nén cục bộ không yêu cầu kết nối mạng cho nội dung tích hợp.

### Quyền sử dụng
Mã TCE được ghi thông tin tác giả; không cấp giấy phép mở mặc định. Sticker Pikachu và đề bài/hình minh họa từ PDF là tài nguyên bên thứ ba, chưa xác minh quyền công bố. Không đưa lên repository công khai hoặc Pages công khai trước khi làm rõ quyền sử dụng. Xem THIRD_PARTY_NOTICES.md.

## English

### Usage
Extract the entire folder and open its root `index.html`. All three apps are independent HTML files with no additional library installation. Mobile local use requires a browser or viewer capable of accessing local HTML and its sibling directories. Use browser Back to return home.

### Structure and updates
- `index.html`: home page.
- `thap-so/index.html`: unchanged Number Tower v0.11.
- `on-tap-lop-1/index.html`: unchanged Grade 1 Review v0.2.
- `photo-slide/index.html`: original TCE Photo Slide v0.3.3 supplied by the author, unchanged.
- `.nojekyll`: static GitHub Pages deployment marker.

Back up the old app, rename the new HTML to `index.html`, and replace only the corresponding app file. Keep folder paths unchanged. The home page needs no edits. The Number Tower embedded inside Grade 1 Review is independent and does not automatically update with the standalone app. Use Git history for rollback. Export comments and back up custom images before changing browser, path or origin; local data may not migrate.

### GitHub
Start with a private repository. Upload the contents of this directory to the repository root, including `.nojekyll`. Once third-party distribution rights are confirmed and the repository is eligible for GitHub Pages, select Settings > Pages > Deploy from a branch > main > /(root) > Save. Use the Pages URL provided by GitHub. Relative links support project sites and custom domains. No service worker/PWA is included; offline use after an online visit is not guaranteed. Extracted local files contain the integrated assets.

### Rights
TCE author attribution is included; no open-source license is granted by default. Third-party Pikachu stickers and PDF exercises/illustrations have not been cleared for public redistribution. Do not publish publicly until rights are resolved. See THIRD_PARTY_NOTICES.md.
