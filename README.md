# Ôn tập Hóa học THPT

Ứng dụng web hỗ trợ học sinh THPT ôn tập Hóa học trực tuyến (Lí thuyết, Bài tập, Quiz theo chương, Thi thử) và giúp giáo viên theo dõi kết quả học tập.

## 1. Cấu trúc thư mục trên GitHub Pages

Đặt tất cả các file cùng một thư mục gốc (chú ý phân biệt chữ hoa/thường và đuôi file):

```text
├── index.html              # Giao diện chính và toàn bộ logic frontend
├── logo.png                # Logo hiển thị ở màn hình đăng nhập và header
├── README.md               # Tài liệu hướng dẫn sử dụng
├── HANDOFF.md              # Tài liệu bàn giao kỹ thuật
│
├── main bg 1.jpg           # Ảnh nền PC - Snoopy & Hóa học
├── main bg 2.jpg           # Ảnh nền PC - Mèo ngủ
├── main bg 3.jpg           # Ảnh nền PC - Hóa học
├── main bg 4.png           # Ảnh nền PC - Màu hồng pastel
├── main bg 5.png           # Ảnh nền PC - Đầm sen
│
├── main bg 1 sp.png        # Ảnh nền SP - Snoopy & Hóa học
├── main bg 2 sp.jpg        # Ảnh nền SP - Gấu ghi chú
├── main bg 3 sp.png        # Ảnh nền SP - Ếch xanh
├── main bg 4 sp.png        # Ảnh nền SP - Màu hồng pastel
└── main bg 5 sp.jpg        # Ảnh nền SP - Khoa học
```

## 2. Tính năng chính

* **Đăng nhập phân quyền:** Sử dụng Email và Mã PIN được giáo viên cấp (học sinh và giáo viên có quyền truy cập khác nhau).
* **Tài liệu Lí thuyết:** Xem trực tiếp PDF theo từng khối (10, 11, 12).
* **Bài tập ôn tập & Thi thử (Split Screen):** Chia đôi màn hình giữa đề PDF và phiếu trả lời (có chấm điểm tự động và đồng hồ đếm ngược cho Thi thử).
* **Quiz theo chương:** Lấy câu hỏi ngẫu nhiên gồm 3 phần (Trắc nghiệm, Đúng/Sai, Trả lời ngắn), chấm điểm và hiển thị giải thích.
* **Quản lý học sinh (Giáo viên):** Thống kê tổng lượt làm bài, số học sinh tham gia, điểm trung bình/cao nhất, kèm bộ lọc theo tên, lớp, khối, loại bài.
* **Tùy chỉnh giao diện (Theme Modal):**
  * Chọn màu nền pastel, màu chữ, font chữ và cỡ chữ.
  * Chọn **ảnh nền từ lưới thumbnail xem trước** (tự động hiển thị bộ ảnh ngang cho PC và bộ ảnh dọc cho Smartphone).
  * Tự động lưu lựa chọn giao diện vào trình duyệt (`localStorage`).
* **Tối ưu đa thiết bị (Responsive):**
  * **PC (> 768px):** Thanh tab nằm ngang.
  * **Smartphone (≤ 768px):** Thu gọn thành nút `☰ Menu` màu xanh dương pastel, bấm vào xổ danh sách dọc và tự đóng sau khi chọn tab.

## 3. Cập nhật ảnh nền mới mà không bị kẹt Cache

Nếu sau này bạn thay đổi file ảnh trên GitHub nhưng giữ nguyên tên file cũ, hãy thêm tham số phiên bản (ví dụ `?v=4`) vào mảng `BG_LIST` trong `index.html` để trình duyệt tự tải ảnh mới ngay lập tức.

## 4. Triển khai (Deploy)

1. Push các thay đổi lên nhánh `main` của repository GitHub.
2. Vào **Settings → Pages** và đảm bảo đã chọn nguồn từ nhánh `main` / `(root)`.
3. Chờ 1–3 phút để GitHub Pages cập nhật (có thể kiểm tra dấu tick xanh trong tab **Actions**).