✦ Atelier Deck — Dàn Hồ Sơ Dự Án Kiến Trúc & Nội Thất

Công cụ dàn trang hồ sơ thiết kế (Portfolio / Concept Deck) chuẩn khổ A4 ngang chạy hoàn toàn trên trình duyệt, thiết kế theo phong cách Liquid Glass Dark Mode (Đen Obsidian · Trắng Sứ · Vàng Champagne).

✨ Tính năng nổi bật

Giao diện Liquid Glass Dark Mode: Nền kính mờ đa lớp (backdrop-filter), lưới kiến trúc tinh mảnh, hiệu ứng ánh sáng Specular Sheen phản chiếu theo con trỏ chuột, có nút chuyển đổi nhanh sang chế độ Sáng.

Tự động gom nhóm theo thư mục: Chỉ cần kéo thả thư mục dự án, ứng dụng sẽ tự động đọc đệ quy các thư mục con để chia thành từng không gian (Phòng khách, Bếp, Phòng ngủ...) và dàn thành các trang A4 hoàn chỉnh.

Thanh định dạng văn bản nổi (Floating Rich-Text Toolbar):

Chỉnh sửa trực tiếp mọi tiêu đề, mô tả, mục lục, chú thích ảnh ngay trên trang A4.

Hỗ trợ In đậm, Nghiêng, Gạch chân, Gạch ngang, In hoa, Tăng/Giảm cỡ chữ theo tỷ lệ giấy (cqw), Căn lề, Bảng màu.

Tích hợp sẵn 17+ font Việt hóa (Serif sang trọng, Sans-Serif kiến trúc, Display nghệ thuật, Mono).

Hỗ trợ nhập tên tải thêm từ Google Fonts và nạp file font cục bộ (.ttf, .otf, .woff, .woff2).

Tùy biến dàn trang linh hoạt:

4 chủ đề giấy A4: Đen Hoàng Kim, Trắng Sứ Tinh Tế, Vàng Kem Đá Vôi, Xám Kiến Trúc.

5 bố cục lưới ảnh: 1, 2, 3, 4 hoặc 6 ảnh mỗi trang; tùy chọn giữ tỷ lệ (contain) hoặc lấp đầy khung (cover).

Quản lý không gian & ảnh: Đổi tên, sắp xếp thứ tự, ẩn/hiện phòng, chọn ảnh bìa dự án, chọn ảnh nền cho trang ngăn phòng, thêm ảnh lẻ trực tiếp.

Thương hiệu hóa: Tải logo studio, chỉnh kích thước, độ mờ và vị trí đặt logo.

Dự án mẫu tức thì: Tích hợp sẵn nút Dự án mẫu tự sinh bộ 10 ảnh kiến trúc và logo bằng Canvas để trải nghiệm ngay mà không cần chuẩn bị ảnh.

Xuất PDF chuẩn A4 ngang: Tối ưu @media print ẩn toàn bộ giao diện điều khiển, giữ nguyên màu nền, font chữ và ngắt trang chính xác từng tờ A4.

Bảo mật tuyệt đối: 100% xử lý cục bộ trên trình duyệt (URL.createObjectURL), hình ảnh không bao giờ được tải lên bất kỳ máy chủ nào.

🚀 Hướng dẫn sử dụng nhanh

1. Chạy ứng dụng

Dự án được đóng gói gọn gàng trong 1 file duy nhất (index.html), không cần cài đặt Node.js hay build tool:

git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>


Mở trực tiếp file index.html bằng trình duyệt hiện đại (Chrome, Edge, Safari, Firefox) hoặc dùng tiện ích Live Server.

2. Cấu trúc thư mục ảnh khuyên dùng

Để ứng dụng tự động chia phòng chuẩn xác nhất, hãy sắp xếp thư mục dự án của bạn theo cấu trúc:

Biet-Thu-Thao-Dien/
├── 01. Phong Khach/
│   ├── 01.jpg
│   ├── 02.jpg
│   └── 03.jpg
├── 02. Bep & Dao Da/
│   ├── 01.png
│   └── 02.webp
└── 03. Phong Ngu Master/
    ├── 01.jpg
    └── 02.jpg


Sau đó kéo thả cả thư mục gốc vào màn hình ứng dụng (hoặc bấm Chọn thư mục).

3. Xuất file PDF sắc nét

Bấm nút Xuất PDF / In ở góc trên bên phải.

Trong hộp thoại in của trình duyệt:

Đích (Destination): Chọn Lưu dưới dạng PDF (Save as PDF).

Bố cục (Layout): Ngang (Landscape).

Khổ giấy (Paper size): A4.

Lề (Margins): Không (None).

Tùy chọn (Options): Bật Đồ họa nền (Background graphics).

🛠️ Công nghệ sử dụng

Core: Vanilla HTML5, CSS3 (Container Queries cqw, CSS Variables, @media print), ES6+ JavaScript.

Typography: Google Fonts API & Web Font Loading API (FontFace).

Zero Dependencies: Không phụ thuộc framework bên ngoài, tốc độ tải tức thì.

📄 Giấy phép

Phát hành theo giấy phép MIT. Bạn có thể tự do sử dụng, chỉnh sửa và tùy biến cho studio hoặc dự án cá nhân của mình.
