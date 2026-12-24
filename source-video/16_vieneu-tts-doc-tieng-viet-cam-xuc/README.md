# VieNeu-TTS-Rust v0.2.5: giọng đọc tiếng Việt tự chỉnh cảm xúc theo ngữ cảnh

- **Nguồn:** https://www.facebook.com/share/r/1cteBjxB7J/
- **Kênh:** Trần Vũ · **Đăng:** 21/12/2026 · **Tải về:** 24/12/2026
- **Định dạng:** 46 giây, 1080×1920, 30 fps, AV1 + AAC

## Nội dung chính
Reel ra mắt phiên bản v0.2.5 của **VieNeu-TTS-Rust**, công cụ mã nguồn mở đọc văn bản tiếng Việt thành giọng nói 48 kHz, chạy trên máy. Điểm mới: tự nhận ngữ cảnh để chỉnh nhịp và cảm xúc đọc. Video cho nghe 6 mẫu, mỗi mẫu hiện kèm câu lệnh và câu được đọc.

| Giây | Mẫu | Giọng | Lệnh hiện trên hình | Câu đọc |
|---|---|---|---|---|
| 0–8 | Mở đầu | | | Sơ đồ 6 mẫu nghe thử |
| 8–12 | 1. Đọc phẳng (mốc so sánh) | Hải Đăng, nam Bắc | `vieneu speak -v hai_dang --prosody off` | "Chiều mưa hôm ấy, con phố bỗng lặng lẽ lạ thường… – Đừng đi mà, ở lại đây đi!" |
| 12–18 | 2. Expressive | Hải Đăng | `--prosody expressive` | Cùng câu trên; dấu "…" đọc chậm và trầm hơn, thoại "!" đọc nhanh và sáng hơn |
| 18–22 | 3. Vui tươi | Trúc Ly, nữ Bắc | `-v truc_ly --emotion vui` | "[vui] [khúc khích] Tin vui tới rồi! Kế hoạch của tụi mình thành công rực rỡ luôn!" |
| 22–26 | 4. Trầm buồn | Thiện Minh, nam Bắc | `-v thien_minh --emotion buon` | "[buồn] [thở dài] Giá như ngày hôm ấy… mình đừng buông tay vội vàng đến thế." |
| 26–35 | 5. Kinh dị | Hải Đăng, mượn mẫu Thiền Tâm Đức | `--emotion-ref thien_tam_duc` | "[kinh dị] Đã quá hai giờ sáng… [cười lạnh] Đừng tưởng căn phòng này không có người… [thì thầm] có ai đó đang đứng sát sau lưng bạn đấy!" |
| 35–39 | 6. Emotion-ref (mượn nhịp) | Thùy Dung, nữ Nam, mượn nhịp Adam bựa | `-v thuy_dung --emotion-ref adam_bua` | "[ừm] Tiếng gì ngoài cửa thế nhỉ? [gấp gáp] Nhanh lên, chạy ra cửa sau ngay lập tức!" |
| 39–46 | Kết | | | Apache-2.0, 32 mẫu so sánh, link nghe thử và link repo |

**Link:**
- Repo: https://github.com/vuisme/VieNeu-TTS-Rust
- Trang nghe đối chiếu mẫu: https://vuisme.github.io/VieNeu-TTS-Rust/emotions/
- Mô hình gốc: https://github.com/pnnbao97/VieNeu-TTS

**Theo repo (xem 24/12/2026):** Apache-2.0, 192 sao; đã có **v0.2.6**, mới hơn video.
- 33 giọng dựng sẵn ba miền; nhân bản giọng từ 3–5 giây ghi âm.
- Một file chạy, không cần Python; Windows, Linux, macOS, Docker; mặc định chạy CPU, GPU là tuỳ chọn.
- Có HTTP API kiểu OpenAI để gắn vào quy trình làm video.
- Dùng thử sau khi tải gói từ Releases:
  ```
  ./vieneu download
  ./vieneu speak -v hai_dang -t "Xin chào" -o hello.wav
  ```

**Lưu ý:** tự nhận ngữ cảnh (`--prosody auto`) là tính năng chính thức, bật sẵn; phần cảm xúc (`--emotion`, `--emotion-ref`) còn thử nghiệm. Ở v0.2.6 cách tạo cảm xúc đã đổi nên kết quả có thể khác video. Tác giả cũng nói đùa trong chú thích "Méo mó có hơn không". Chưa cài thử và chưa nghe âm thanh, nên ghi chú này không đánh giá chất lượng giọng. Chỉ nhân bản giọng khi được người đó cho phép.

## Phong cách hình ảnh
- **Nền:** xanh đen gần như đen, lưới mờ, quầng sáng màu ở góc. Quầng sáng đổi theo cảm xúc từng mẫu.
- **Màu theo cảm xúc:** xanh ngọc (tự động), vàng + xanh lá (vui), xanh dương (buồn), đỏ hồng (kinh dị), tím + cam (mượn nhịp). Viền thẻ, sóng âm và nhãn cùng đổi màu, nên tắt tiếng vẫn hiểu tông giọng.
- **Khung cố định cho mỗi mẫu:** nhãn "Mẫu 1/6" → tên cảm xúc cỡ lớn → tên giọng → thẻ sóng âm → dòng lệnh → thẻ câu đang đọc. Câu đang đọc phóng to, câu còn lại thu nhỏ và mờ.
- **Hình minh hoạ âm thanh:** sóng âm và vòng cột tần số nhảy liên tục; thêm chi tiết hợp cảm xúc như mưa rơi (buồn), radar quét (kinh dị), sao lấp lánh (vui).
- **Chữ:** sans rất đậm cho tiêu đề, mono cho lệnh, nhãn và thông số.
- **Mở và kết:** mở bằng sơ đồ toả tròn 6 nhánh, kết bằng tên lửa và khung link viền cam. Có thanh tiến độ và đồng hồ giây ở đáy.
- **Điểm hay để học:** đặt mẫu "đọc phẳng" trước rồi đọc lại đúng câu đó với tính năng mới, người xem tự nghe ra khác biệt.
- **Điểm cần lưu ý:** nhiều thông số kỹ thuật và chữ rất nhỏ, khó đọc trên điện thoại; khoảng 1/4 dưới khung để trống.
