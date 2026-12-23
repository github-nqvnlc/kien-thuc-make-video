# 5 agent mã nguồn mở dựng video thay bạn

- **Nguồn:** https://www.facebook.com/share/r/1HTWb277w1/
- **Kênh:** Nguyễn Đình Chung · **Đăng:** 22/12/2026 · **Tải về:** 23/12/2026
- **Định dạng:** 40 giây, 1080×1920, 30 fps, AV1 + AAC

## Nội dung chính
Reel dạng danh sách cho người không biết dựng video: 5 công cụ mã nguồn mở, mỗi cái dựng theo một kiểu.

| Giây | # | Repo | Video nói | Theo README của repo (xem 23/12/2026) |
|---|---|---|---|---|
| 4–9 | 1 | [OpenFilm](https://github.com/openfilm/openfilm) | Agent dựng cả video, bạn chỉ vào chỗ nào nó sửa chỗ đó. Có timeline thật, có bản Windows | MIT, 11.129 sao. App macOS/Windows hoặc dùng làm skill cho Claude Code, Codex. Sửa tay được từng phần tử; xuất timeline sang Premiere, Final Cut, DaVinci |
| 9–14 | 2 | [LumReels](https://github.com/lumtekvn/lumreels) | Người Việt làm. Gõ chữ, chọn kiểu, nó dựng video dọc. Giọng đọc tiếng Việt | MIT, 987 sao. Hơn 160 phong cách; giọng Việt (VieNeu) chạy trên máy; AI viết cảnh dùng Claude, OpenRouter, DeepSeek, Gemini hoặc model cục bộ |
| 14–18 | 3 | [contentskills](https://github.com/blotato/contentskills) | Agent viết kịch bản hình, bạn duyệt, nó mới dựng. Chạy trên máy | MIT, 1.026 sao. Xem trước và ghi chú trong web app; cần Node 22+, FFmpeg, uv; bản đầy đủ khoảng 2,5 GB, bản nhẹ khoảng 1 GB |
| 18–23 | 4 | [animation-styles](https://github.com/deenukhan/animation-styles) | Một cảnh vẽ lại 39 kiểu, toàn bằng code, không cần AI tạo ảnh | MIT, 482 sao. Skill cho Claude Code, vẽ bằng Remotion; phim mẫu dài 5 giây, không tiếng |
| 23–28 | 5 | [make-the-film](https://github.com/JamesDimachkie/make-the-film) | Một câu lệnh, agent tự vẽ từng khung hình thành phim | Apache-2.0, 986 sao. Skill 57 dòng, không có mẫu sẵn; agent tự viết renderer và âm thanh |

Lệnh cài có trong README của repo:
```
npx skills add openfilm/openfilm
npx skills add JamesDimachkie/make-the-film
```

**Kết luận của video (28–34 giây):** đừng cài cả năm. Muốn tự sửa chọn số 1, muốn giọng Việt chọn số 2, muốn đổi kiểu vẽ chọn số 4.

**Kêu gọi (34–40 giây):** "Bạn đang dựng bằng gì?", bình luận CapCut, Premiere hay nhờ người; theo dõi để nhận danh sách tiếp theo.

**Lưu ý:** miễn phí là phần mềm; AI coding agent hoặc API đi kèm vẫn có thể tốn phí. Chưa cài thử công cụ nào. Lời thoại lấy từ phụ đề trên hình, chưa nghe âm thanh.

## Phong cách hình ảnh
- **Nền:** xanh lá đậm có lưới ô vuông mảnh, giữ nguyên suốt video, giống bảng học hoặc thảm cắt giấy.
- **Màu:** chỉ 4 màu: xanh nền, trắng, vàng tươi (ô số, sao GitHub, từ đang đọc) và đen xanh (nhãn, chữ trên thẻ).
- **Khung cố định cho mỗi mục:** ô số vàng + tên + địa chỉ repo ở trên; clip demo viền trắng như ảnh in ở giữa; nhãn sao vàng góc dưới phải; hai nhãn đen nêu điểm mạnh góc dưới trái; phụ đề ở dưới.
- **Chất giấy cắt dán:** thẻ và ảnh nghiêng nhẹ 1–3 độ, cạnh cắt lệch, bóng đổ cứng.
- **Chữ:** sans rất đậm; tiêu đề in hoa hai dòng. Phụ đề một câu ngắn, từ đang đọc đổi vàng (karaoke).
- **Chuyển động:** thẻ trượt vào và xếp chồng lần lượt; số sao chạy đếm; nhãn dán lên theo lời đọc. Clip demo luôn chuyển động nên nền tĩnh không nhàm.
- **Nhịp:** hiện cả danh sách ngay giây đầu, mỗi mục khoảng 5 giây, sau đó có đoạn chốt "ai nên chọn cái nào" rồi mới kêu gọi bình luận.
- **Điểm cần lưu ý:** khoảng 1/4 dưới khung để trống (tránh giao diện Reels); địa chỉ repo nhỏ, khó đọc trên điện thoại.
