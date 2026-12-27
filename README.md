# Nhà Máy Gấp Giấy — Dành cho Minh Khôi

Game gấp giấy và đục lỗ đối xứng sáng tạo, tối ưu cho **iPhone & iPad** (Safari + PWA chơi offline).

## Cấu trúc thư mục
- `index.html` — Toàn bộ game (HTML5 Canvas + CSS + Web Audio API)
- `manifest.json` — Cấu hình Thêm vào Màn hình chính (PWA)
- `sw.js` — Service Worker lưu offline sau lần mở đầu tiên
- `icon.svg` — Icon ứng dụng

## Đưa lên GitHub Pages (miễn phí, có HTTPS)
1. Tạo một repository mới trên GitHub (ví dụ: `nha-may-gap-giay`, chọn **Public**).
2. Chọn **Add file → Upload files**, kéo thả cả 4 file (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) rồi bấm **Commit changes**.
3. Vào **Settings → Pages**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `(root)` → bấm **Save**.
4. Đợi ~1 phút, GitHub cấp link: `https://<ten-tai-khoan>.github.io/nha-may-gap-giay/`.

## Cài lên iPhone / iPad cho Minh Khôi
1. Mở link trên bằng **Safari**.
2. Bấm nút **Chia sẻ (↑)** → chọn **Thêm vào Màn hình chính (Add to Home Screen)**.
3. Từ lần sau, Minh Khôi bấm thẳng icon ngoài màn hình là chơi toàn màn hình cả khi không có Wi-Fi/4G!
