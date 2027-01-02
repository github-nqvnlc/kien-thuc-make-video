# QUAN-Transcribe: chép lời tiếng Việt siêu nhanh

- **Nguồn:** https://www.facebook.com/share/r/15DgydUsAer/
- **Kênh:** Nghiền AI · **Đăng:** 29/12/2026 · **Tải về:** 02/01/2027
- **Định dạng:** 54 giây, 1080×1920, 30 fps, AV1 + AAC

## Nội dung chính
Giới thiệu **QUAN-Transcribe**, model chuyển giọng nói tiếng Việt thành chữ của Quan Nguyễn (`qnguyen3`), chạy trên máy. Model xây trên EmbeddingGemma 2 của Google, 356 triệu tham số.

| Giây | Phần | Nội dung |
|---|---|---|
| 0–6 | Mở đầu | Chép lời nhanh gấp 3.713 lần thời gian thực |
| 6–10 | Là gì | Trang model trên Hugging Face, xây trên EmbeddingGemma 2 |
| 10–14 | Vì sao nhanh | Chạy một lượt ra cả câu, không đoán lần lượt từng từ như Whisper |
| 14–20 | Tốc độ | Trên cùng card H100: QUAN 3.713×, PhoWhisper-large 197×, Whisper large-v3 193× |
| 20–26 | Tỉ lệ sai (WER) | QUAN 6,87%, Gemini-Flash-3.8 6,92%, ElevenLabs Scribe v2 7,08%, PhoWhisper-large 7,21% |
| 26–30 | Chế độ trực tiếp | Chép từ micro, cập nhật mỗi 0,48 giây |
| 30–34 | Cài đặt | Một lệnh pip; chạy trên NVIDIA, Mac chip M hoặc CPU |
| 34–40 | Lưu ý | Đầu ra viết thường, không dấu câu, số viết bằng chữ; phải đồng ý điều khoản Gemma mới tải được |
| 40–44 | Cẩn thận | Có repo giả cùng tên, chỉ cài từ `qnguyen3` |
| 44–54 | Kết | Lưu lại để làm phụ đề; kêu gọi bình luận và đăng ký |

**Link:**
- Repo: https://github.com/qnguyen3/QUAN-Transcribe
- Model: https://huggingface.co/qnguyen3/QUAN-Transcribe-1.0

**Cách dùng (theo README của repo):** đồng ý điều khoản ở trang `google/embeddinggemma-2` trên Hugging Face, đăng nhập bằng `hf auth login`, rồi:
```
pip install git+https://github.com/qnguyen3/QUAN-Transcribe
quan-transcribe audio.wav
quan-transcribe --mic
```
Thêm `--lm` để chính xác hơn (trên bộ FLEURS test, lỗi giảm từ 7,10% còn 5,03%), cần cài thêm gói `[lm]` và trình biên dịch C++.

**Lưu ý:**
- **Chưa xuất được phụ đề có mốc thời gian.** Video gợi ý dùng để làm phụ đề, nhưng xem mã nguồn ngày 02/01/2027 thì công cụ chỉ in ra chữ, không có file SRT hay thời điểm từng câu. Muốn làm phụ đề phải khớp thời gian bằng công cụ khác (như WhisperX ở `../06_6-repo-dich-phu-de-video`) và tự thêm dấu câu, viết hoa.
- Con số 3.713× đo trên card H100, loại dùng trong máy chủ. Máy cá nhân sẽ chậm hơn nhiều; video không có số đo cho Mac hay CPU.
- Bảng so sánh do chính tác giả chạy, và chênh lệch độ chính xác với Gemini, ElevenLabs rất nhỏ. Video có ghi rõ cả hai điều này.
- Chế độ micro cần GPU để theo kịp lời nói; trên CPU chữ hiện chậm ở câu dài (theo README).
- Repo không có file giấy phép cho phần mã; trọng số model theo điều khoản Gemma. Đọc trước khi dùng thương mại.
- Cảnh báo repo giả có cơ sở: tìm trên GitHub có một repo trùng tên, 0 sao, của tài khoản khác, mô tả gần giống. Chưa mở hay kiểm tra nội dung repo đó. Repo chính có 60 sao.
- Chưa cài thử và chưa nghe âm thanh; lời đọc lấy từ phụ đề trên hình.

## Phong cách hình ảnh
- Cùng kênh và cùng khuôn với `../11_deslop-please-soi-code-ai`: nền xanh đen gần như đen, hạt sáng mờ trôi, quầng sáng đổi màu theo cảnh, logo cố định góc trên phải.
- **Khung lặp lại:** nhãn nhỏ in hoa → tiêu đề 1–2 dòng, từ khoá tô gradient → một hình minh hoạ → phụ đề.
- **Màu mang nghĩa:** xanh ngọc = tốc độ, tím = model và độ chính xác, đỏ = ghi trực tiếp và cảnh báo, xanh lá = cài đặt, vàng = lưu ý.
- **Phụ đề:** 3–5 từ mỗi lần, chữ trắng đậm, từ đang đọc có nền tím.
- **Bằng chứng ngay trên hình:** ảnh chụp trang Hugging Face trong cửa sổ trình duyệt, phóng vào đúng ô số liệu rồi khoanh viền sáng.
- **Chuyển động:** số đếm chạy, thanh so sánh dài ra, lệnh gõ từng chữ, con dấu đỏ "GIẢ MẠO" đóng lên thẻ.
- **Điểm hay để học:** so sánh hai cách chép lời bằng hai thẻ cạnh nhau, một bên gõ từng từ, một bên hiện cả câu. Cảnh minh hoạ đều ghi "không phải tốc độ thật", số liệu ghi "do tác giả tự chạy", nên đáng tin.
- **Điểm cần lưu ý:** khoảng trống lớn giữa hình minh hoạ và phụ đề; bảng số liệu chụp lại rất nhỏ trước khi phóng to.
