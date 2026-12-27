# Nhà Máy Gấp Giấy — Minh Khôi (v2)

Game gấp giấy và đục lỗ đối xứng sáng tạo dành riêng cho **Minh Khôi**, tối ưu cho **iPhone & iPad** (Safari + PWA chơi offline).

## Danh sách file cần upload lên GitHub
- `index.html` — Toàn bộ game v2 (tối ưu 60fps bằng cache layer, giọng đọc tiếng Việt `speechSynthesis`, 8 thử thách, lưu công thức JSON, xuất thiệp PNG)
- `manifest.json` — Cấu hình Thêm vào Màn hình chính (PWA)
- `sw.js` — Service Worker v2 lưu offline sau lần mở đầu tiên
- `icon.svg`, `icon-180.png`, `icon-512.png` — Bộ icon sắc nét chuẩn iOS & Android

## Tính năng mới ở bản v2
- **Giọng đọc cổ vũ tiếng Việt (nút `🗣️`):** Đọc *"Minh Khôi..."* khi gấp giấy, bấm lỗ, mở hoa văn và đạt sao. *(Nhớ tắt nút gạt Im lặng bên hông iPhone/iPad và tăng âm lượng!)*
- **Cache giấy thông minh (60fps, mát máy):** Chỉ vẽ lại mặt giấy khi có thay đổi màu, kiểu gấp hoặc lỗ đục.
- **Sổ sưu tập siêu nhẹ:** Lưu công thức JSON (lên tới 100 tác phẩm), bấm **Sửa** để đổi màu / đục thêm lỗ từ mẫu cũ.
- **Thiệp ảnh chia sẻ:** Bấm **Thiệp** để xuất ảnh PNG có khung pastel + dòng chữ *"Tác phẩm của Minh Khôi"* gửi qua Zalo.
- **8 mẫu thử thách + Huy hiệu sao:** Lưu số sao cao nhất của từng mẫu và khoanh tròn gợi ý chỗ còn thiếu nếu chưa đủ 3 sao.
- **Hướng dẫn 3 bước lần đầu:** Minh họa trực quan **Gấp → Đục → Mở** và mở khóa âm thanh/giọng nói ngay lần chạm đầu tiên.
