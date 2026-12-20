# ♠♥ Poker Bạn Bè

Texas Hold'em tiếng Việt chơi online cùng bạn bè, chạy hoàn toàn trên trình duyệt (một file `index.html`).

- Bảng **Thứ tự bài** luôn hiển thị, tự tô sáng bộ bài bạn đang có
- Đặt tên, chọn / kéo thả / **Ctrl+V dán** ảnh đại diện
- Chat với **bong bóng** hiện ngay trên đầu người nói
- Thêm máy (bot) để luyện tập
- Tối đa 8 người, có side pot, hẹn giờ 40 giây mỗi lượt

## Cách chơi
1. Một người bấm **Tạo phòng** (người này là chủ phòng, cần giữ tab mở trong lúc chơi).
2. Bấm **🔗 Mời bạn** để sao chép link và gửi cho bạn bè, hoặc đọc mã phòng 5 ký tự.
3. Khi đủ người, chủ phòng bấm **▶ Bắt đầu**.

## Đưa lên GitHub Pages
1. Tạo repository mới trên github.com (để **Public**).
2. **Add file → Upload files**, kéo `index.html` (và `README.md`) vào, bấm **Commit changes**.
3. **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
4. Sau 1–2 phút, trang có địa chỉ `https://<tên-github>.github.io/<tên-repo>/`.

Kết nối giữa người chơi dùng WebRTC (PeerJS), không cần máy chủ riêng.
