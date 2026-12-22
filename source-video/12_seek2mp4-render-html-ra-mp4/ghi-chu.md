# seek2mp4: render animation HTML ra MP4 nhanh hơn chụp màn hình từng frame

- **Nguồn:** https://www.facebook.com/share/v/1G3ZKoPe1L/
- **Kênh:** Thành Nam 🎲 (tác giả công cụ, có gắn hashtag J2TEAM) · **Đăng:** 21/12/2026 · **Tải về:** 21/12/2026
- **Định dạng:** 1 phút 11 giây, 1920×1080 (ngang), 30 fps, AV1 + AAC

## Nội dung chính
**Vấn đề:** nhờ AI viết trang HTML có animation thì nhanh, nhưng xuất ra MP4 lại chờ lâu. Cách phổ biến (Playwright) là lặp từng frame: tua → chụp màn hình → nén JPEG/PNG → đẩy ra khỏi trình duyệt → giải nén → ffmpeg encode. Video 10 giây 60 fps phải lặp 600 lần.

**Giải pháp:** `seek2mp4`, đưa vào file HTML, trả về video H.264.

| Khoảng giây | Cảnh | Ý chính |
|---|---|---|
| 0–9 | "Code xong rồi. Còn render MP4?" | Thanh Playwright bò chậm, thanh seek2mp4 "chưa chạy" |
| 9–15 | "Cùng trang HTML. Cùng máy." | Hai bên đua, seek2mp4 xong trước: 5× |
| 15–30 | "Vì sao nhanh hơn?" | Playwright: GPU → CPU (readback, JPEG, CDP, decode) → GPU. seek2mp4: đi thẳng D3D11 → NVENC, không rời GPU |
| 30–44 | "Đồng hồ ảo" | Đồng hồ thật bị lặp/rớt frame khi máy bận. Đồng hồ ảo: frame N luôn đúng N/fps, nên chia được cho 4 worker chạy song song |
| 44–58 | "Motion blur thật" | 1 mẫu/frame thì vật nhảy cóc; 8 mẫu/frame trộn lại thành vệt mờ. Cùng bật blur: 14,5×; thêm `--nvof`: 31× |
| 58–66 | "Đua lại, lần này có blur." | 31×. Đo trên RTX 5060; không có GPU vẫn 1,5–2,7× |
| 66–71 | `npx seek2mp4` | Link GitHub |

**Thông tin thêm trong bài đăng:**
- GPU Intel dùng QuickSync; iGPU HD 630 nhanh hơn 3,9×.
- Có adapter cho Remotion và HyperFrames. Kiểu HTML khác cần AI dùng skill đi kèm (`seek2mp4 skill`) để chỉnh cho hợp.
- Cần Node.js 22.12+; Linux/macOS cần thêm ffmpeg. Chưa tối ưu cho Mac Apple Silicon.
- Lệnh tác giả đưa ra:
  ```
  npx -y seek2mp4 setup
  npx seek2mp4 render page.html -o out.mp4 --width 1080 --height 1920 --fps 60 --duration 3
  ```
- Tác giả nói rõ công cụ chỉ tối ưu khâu lấy frame ra và encode, không làm trình duyệt vẽ nhanh hơn.

**Repo:** https://github.com/TongDucThanhNam/seek2mp4
Xem trên GitHub ngày 21/12/2026: giấy phép Apache-2.0, JavaScript, 97 sao, tạo ngày 11/12/2026 (còn rất mới).

**Lưu ý:** các con số tốc độ là do tác giả tự đo, chưa chạy thử lại. Ghi chú dựa trên hình và bài đăng, chưa nghe âm thanh.

## Phong cách hình ảnh
- **Một bố cục giữ suốt video:** tiêu đề lớn trên cùng, hai thanh ngang (Playwright trên, seek2mp4 dưới), hệ số tốc độ bên phải, một câu phụ đề dưới cùng. Chỉ phần ruột của hai thanh đổi theo từng ý.
- **Hai thanh đóng nhiều vai:** cuộn phim/thanh tiến độ → sơ đồ GPU/CPU → dãy ô frame đánh số → đường chạy của quả bóng → quay lại cuộc đua.
- **Màu:** nền đen có vạch dọc mờ. Trắng = Playwright, đỏ cam = tiến độ seek2mp4 (cũng dùng đánh dấu frame bị lặp), xanh dương = GPU, nâu cam = CPU, vàng = kết quả và số liệu của seek2mp4.
- **Chữ:** tiêu đề sans rất đậm, rộng, in hoa; nhãn kỹ thuật dùng font mono; hệ số "5×", "31×" dùng chữ nén cao, to nhất khung hình.
- **Chuyển động:** từng chữ cái rơi xuống có vệt mờ; tiêu đề cũ trượt xuống và mờ đi. Đổi cảnh bằng cách hoà màu ngay trong thanh, không cắt cảnh.
- **Kể chuyện:** mở bằng cuộc đua, giải thích ở giữa, rồi đua lại với con số lớn hơn. Hệ số chạy tăng dần 5× → 31×.
- **Điểm cần lưu ý:** khung ngang, phần dưới còn trống nhiều; nhãn kỹ thuật (CDP, READBACK, D3D11, NVENC) khó hiểu với người không làm kỹ thuật.
