# explainer-video: skill AI dựng video giải thích theo 100+ phong cách kênh YouTube

- **Nguồn:** https://www.facebook.com/share/r/1HtqwTqqi3/
- **Kênh:** Cong Le · **Đăng:** 22/12/2026 · **Tải về:** 23/12/2026
- **Định dạng:** 40 giây, 1080×1920, 30 fps, AV1 + AAC

## Nội dung chính
Reel giới thiệu repo **explainer-video**: một AI skill mã nguồn mở, dựng video giải thích (explainer) hoàn toàn bằng code, theo phong cách của các kênh hoạt hình YouTube lớn. Chú thích bài đăng chỉ có "repo tạo video tự động"; video nói link repo ở phần bình luận.

| Khoảng giây | Cảnh | Ý chính |
|---|---|---|
| 0–4 | Số đếm loạn ký tự rồi chốt "100+" | 100+ phong cách hoạt hình, lấy cảm hứng từ các kênh YouTube lớn; lưới icon hiện dần, rồi thẻ repo GitHub |
| 4–9 | Thẻ "Explainer Video" (`skills/explainer-video/SKILL.md`) | Mã nguồn mở, AI Skill, chạy trên Claude Code và Codex |
| 10–18 | "Đầu vào" | Ý tưởng / Kịch bản / Bài báo → gõ lệnh "biến bài này thành video giải thích" → chọn phong cách (132 style): bản đồ kiểu Vox, khoa học kiểu Kurzgesagt, toán kiểu 3Blue1Brown |
| 18–25 | `scene.js`, "AI viết" | AI gõ code cảnh (bản đồ Việt Nam, tuyến Hà Nội → TP.HCM), render 1080p 30 fps MP4, có giọng đọc và phụ đề |
| 26–30 | "Chi phí" | API tạo ảnh/video: $0 |
| 31–33 | Giấy phép | MIT, cài bằng 1 dòng lệnh |
| 34–40 | Kêu gọi | "Dám mở kênh YouTube chỉ bằng code?", "Link repo ở phần bình luận" |

**Repo:** https://github.com/doorlessai/explainer-video
- Xem trên GitHub ngày 23/12/2026: giấy phép MIT, 5.320 sao (video quay lúc 2,8K sao, 412 fork), tạo ngày 06/12/2026.
- Mô tả repo: dựng lại phong cách của 100+ kênh YouTube 3D/hoạt hình (Vox, Kurzgesagt, Fern, 3Blue1Brown…) bằng Three.js và Canvas, không tốn tiền AI tạo video. Dùng được với Claude Code, Codex, Antigravity, Cursor.
- Lệnh cài trong README (video chỉ hiện dở "npx skills add doorlessa…"):
  ```
  npx skills add doorlessai/explainer-video
  ```

**Lưu ý:** "$0" là không tốn API tạo ảnh/video; vẫn tốn phí dùng AI coding agent. Video không nói giọng đọc lấy từ đâu. Chưa chạy thử skill, chưa nghe âm thanh.

## Phong cách hình ảnh
- **Giao diện "sản phẩm":** nền xanh đen rất tối có lưới ô vuông mờ và quầng sáng tím ở giữa. Mọi thứ là thẻ UI bo góc (thẻ file, ô nhập lệnh, danh sách chọn, cửa sổ code, thanh render), như đang xem bản demo một app.
- **Màu:** một màu nhấn tím-lavender cho số lớn, con trỏ, thanh tiến độ, dấu tick và nút; chữ trắng/xám. Icon trong lưới dùng thêm cam, xanh ngọc, hồng cho vui mắt.
- **Chữ:** sans đậm cho tiêu đề và số lớn ("100+", "$0", "MIT"); mono giãn chữ, in hoa, nhỏ cho nhãn ("ĐẦU VÀO", "CHI PHÍ", "GIẤY PHÉP"); code dùng font mono.
- **Chuyển động:** số đếm kiểu ký tự loạn rồi chốt (scramble); chữ và code hiện theo kiểu gõ phím có con trỏ nhấp nháy; thẻ mờ dần vào/ra, không cắt cảnh. Mỗi cảnh chỉ một ý, nhiều khoảng trống.
- **Nhịp:** khoảng 3–6 giây một ý, đi theo đúng quy trình dùng (đầu vào → chọn style → AI viết code → render → chi phí → cài đặt → kêu gọi).
- **Điểm cần lưu ý:** nội dung chỉ chiếm nửa trên khung dọc, nửa dưới gần như trống; chữ nhãn rất nhỏ, khó đọc trên điện thoại. Cảnh chọn style chọn "kiểu 3Blue1Brown" nhưng code và hình render lại là bản đồ kiểu Vox.
