# Tài liệu Bàn giao Kỹ thuật (Handoff Document)

**Dự án:** Web Ôn tập Hóa học THPT  
**Kiến trúc:** Static Frontend (Single-file `index.html` trên GitHub Pages) + Google Apps Script Backend (Google Sheets làm Database).

---

## 1. Kết nối Backend (API)

Biến cấu hình nằm ở đầu thẻ `<script>` trong `index.html`:
* `API_URL`: Đường dẫn Web App của Google Apps Script.

### Các endpoint đang sử dụng:
* `POST` (`action: "login"`): Xác thực Email + Mã PIN, trả về thông tin user (`hoTen`, `lop`, `khoi`, `quyen`).
* `GET` (`?action=init`): Tải cấu hình trang (`Tieu_De_Web`, `Thong_Bao_Trang_Chu`, số câu Quiz, thời gian) và danh sách tài liệu (`LiThuyet`, `BaiTap`, `ThiThu`).
* `GET` (`?action=getQuizMeta`): Lấy danh sách Khối và Chương cho phần Quiz.
* `GET` (`?action=getQuiz&khoi=...&chuong=...`): Lấy bộ câu hỏi ngẫu nhiên theo chương.
* `GET` (`?action=getHistory&email=...`): Lấy lịch sử làm bài của cá nhân.
* `GET` (`?action=getAllHistory&email=...`): Lấy toàn bộ lịch sử (chỉ dành cho tài khoản có `quyen === "GV"`).
* `POST` (`action: "submitResult"`): Lưu điểm và chi tiết bài làm về Google Sheets.

---

## 2. Cấu hình Giao diện & Ảnh nền PC/SP

### Mảng cấu hình `BG_LIST`:
Nằm trong `<script>` của `index.html`, quy định cặp ảnh ngang (PC) và dọc (SP) kèm màu nền dự phòng hòa vào viền ảnh:
```javascript
const BG_LIST = [
  { id: "",  name: "Không dùng ảnh",       pc: "",              sp: "",                  color: "#f1f5f9" },
  { id: "1", name: "Snoopy & Hóa học",     pc: "main bg 1.jpg", sp: "main bg 1 sp.png",  color: "#f7f4ec" },
  { id: "2", name: "Mèo ngủ / Gấu ghi chú", pc: "main bg 2.jpg", sp: "main bg 2 sp.jpg",  color: "#cfe0eb" },
  { id: "3", name: "Hóa học / Ếch xanh",   pc: "main bg 3.jpg", sp: "main bg 3 sp.png",  color: "#d5e8ea" },
  { id: "4", name: "Màu hồng pastel",      pc: "main bg 4.png", sp: "main bg 4 sp.png",  color: "#fce8ee" },
  { id: "5", name: "Đầm sen / Khoa học",   pc: "main bg 5.png", sp: "main bg 5 sp.jpg",  color: "#c8e6df" }
];
```

### Logic tự động chuyển đổi thiết bị:
* Hàm `isMobileView()` kiểm tra `window.innerWidth <= 768`.
* Khi thay đổi kích thước hoặc xoay màn hình (`window.resize`), hàm `applyBackgroundImage()` và `renderBgThumbnails()` tự động cập nhật đúng bộ ảnh PC hoặc SP.
* CSS `@media (max-width: 768px)` chuyển `background-attachment` từ `fixed` sang `scroll` và dùng `min-height: 100dvh` để tránh lỗi vỡ/lệch nền trên Safari iOS và Chrome Android.

### Lưu trữ phía client (`localStorage`):
* `hoa_user`: Lưu phiên đăng nhập của người dùng.
* `hoa_theme`: Lưu cấu hình giao diện cá nhân (`bgColor`, `bgId`, `textColor`, `font`, `size`).

---

## 3. Lưu ý bảo trì & Nâng cấp

* **Tên file & Cache:** GitHub Pages phân biệt chữ hoa/thường và đuôi file (`.jpg` khác `.png`). Khi thay ảnh mới trùng tên cũ, thêm `?v=x` vào `BG_LIST` để phá cache trình duyệt cho tất cả người dùng.
* **Dọn dẹp thư mục:** Nên xóa các file ảnh cũ không còn sử dụng (như `LOGO.png`, bản trùng khác đuôi) để repo gọn gàng.
* **Logo:** Đang trỏ tới `logo.png` nằm cùng cấp với `index.html`.
* **Nút Menu SP:** Sử dụng class `.mobile-menu-btn` với tông màu xanh dương pastel (`#bfdbfe` / chữ `#1e3a8a` / viền `#93c5fd`).