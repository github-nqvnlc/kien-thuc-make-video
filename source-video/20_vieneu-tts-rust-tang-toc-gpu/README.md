# VieNeu-TTS-Rust v0.2.8: chạy nhanh hơn trên GPU, sửa lỗi nhân bản giọng

- **Nguồn:** https://www.facebook.com/share/r/1FZc21Hu2a/
- **Kênh:** Trần Vũ · **Đăng:** 29/12/2026 · **Tải về:** 30/12/2026
- **Định dạng:** 1 phút 2 giây, 1080×1920, 30 fps, AV1 + AAC

## Nội dung chính
Reel giới thiệu lại toàn bộ **VieNeu-TTS-Rust** (công cụ mã nguồn mở đọc tiếng Việt, chạy trên máy) nhân bản v0.2.8 và mốc 220 sao. Cùng tác giả và công cụ với `../16_vieneu-tts-doc-tieng-viet-cam-xuc` (v0.2.5, tập trung vào cảm xúc giọng đọc).

Theo chú thích bài đăng, bản này sửa lỗi sinh chậm trên GPU CUDA và macOS Apple Silicon, cùng các lỗi nhân bản giọng.

| Giây | Phần | Nội dung trên hình |
|---|---|---|
| 0–6 | Mở đầu | Python + PyTorch 2,4 GB bị gạch chéo, thay bằng 1 file Rust 13 MB; âm thanh 48 kHz |
| 6–16 | 4 model | Base 343 MB (0,7 GB RAM), Q8 186 MB (0,45 GB RAM), Nano 24 kHz cho VPS 1 GB RAM (0,36 GB RAM), Custom tải từ HuggingFace |
| 16–21 | 33 giọng | Bắc 21, Trung 2, Nam 10 |
| 21–27 | Nhân bản giọng | Từ 3–5 giây ghi âm; tách nhạc nền, khử nhiễu, tạo 4 bản rồi chọn bản giống nhất |
| 27–33 | 9 cảm xúc | Đọc đúng số và từ Anh–Việt; có tiếng đệm như `[cười]` |
| 33–40 | Tốc độ trên CPU | 35 giây âm thanh sinh trong 6,1 giây (nhanh gấp 5,7 lần thời gian thực); RAM 1,5 GB của Python còn 0,45 GB; lúc nghỉ 42 MB |
| 40–48 | GPU v0.2.8 | CUDA và Apple Metal; xử lý gộp 32 đoạn, phát trực tiếp 16 luồng |
| 48–54 | Cách chạy | `vieneu download`, `vieneu speak -v hai_dang`, `vieneu serve`; API kiểu OpenAI, Docker |
| 54–62 | Kết | Link repo; "100% giọng video do chính nó tạo" |

**Link:**
- Repo: https://github.com/vuisme/VieNeu-TTS-Rust
- Mô hình gốc: https://github.com/pnnbao97/VieNeu-TTS

**Đối chiếu với repo (xem 30/12/2026):** Apache-2.0, 236 sao; v0.2.8 ghi ngày 25/12/2026.
- **Chọn model:** `base` cho máy từ 2 GB RAM, giọng tốt nhất và là mặc định; `q8` cho máy ít RAM; `nano` chỉ có 11 giọng riêng, 24 kHz.
- **Bật GPU trên Mac chip Apple:** gói tải sẵn đã hỗ trợ, chỉ cần thêm `--gpu`.
- **Bật GPU NVIDIA:** gói tải sẵn cho Windows và Linux là bản CPU. Muốn có tốc độ GPU mới phải dùng Docker `:cuda12` hoặc tự biên dịch với `--features cuda`.
- **Sửa lỗi nhân bản giọng nằm ở v0.2.7:** không còn sinh thừa 4 bản khi máy thiếu bộ chấm điểm giọng (nhanh hơn khoảng 3,5–4 lần), và không còn lẫn điểm giữa các giọng đã lưu.

**Lưu ý:**
- Con số 6,1 giây đo với model `q8`, bản v0.2.2, trên laptop Ryzen 7 7445HS. Model `base` mất 11,7 giây trên cùng máy.
- "38×" (110 giây xuống 2,9 giây) là so bản cũ với bản mới của chính công cụ, model `q8`, Windows bị giới hạn 1 nhân; trên Linux là 43 xuống 7,4 giây. Không phải so với Python.
- Video không đưa số đo tốc độ GPU, chỉ nêu số đoạn và số luồng xử lý cùng lúc.
- Tác giả lưu ý nhân bản giọng có thể ra kết quả không chính xác, kể cả ở bản Python gốc, do giới hạn của model. Chỉ nhân bản giọng khi được người đó cho phép.
- Chưa cài thử và chưa nghe âm thanh, nên ghi chú này không đánh giá chất lượng giọng.

## Phong cách hình ảnh
- **Nền:** mây khói và tia chớp mờ trên nền tối, phía dưới là lưới phối cảnh kiểu sân khấu. Mỗi phần đổi một tông: cam đỏ → xanh dương → tím xanh → hồng tím → xanh lá → nâu cam → tím → xanh ngọc → cam.
- **Khung cố định:** tiêu đề lớn tô gradient + dòng phụ chữ mono → các thẻ tối viền phát sáng → một câu chốt trong viên thuốc đen → dải sóng âm chạy suốt chiều ngang. Chỉ phần thẻ đổi theo nội dung.
- **Biến số liệu thành hình:** vòng tròn cho dung lượng model, đồng hồ kim cho tốc độ, cột so sánh RAM, bản đồ Việt Nam sáng theo miền đang nói, vòng tròn cảm xúc có kim quay.
- **Nhấn theo lời:** thẻ đang nói tới sáng lên, các thẻ khác tối đi.
- **Sóng âm:** luôn nhảy theo nhịp và lặng xuống giữa các phần, nên cảnh tĩnh vẫn có chuyển động.
- **Chuyển cảnh:** dải cam chéo quét ngang, sọc nhiễu kiểu glitch; các cảnh khác đổi nhanh.
- **Điểm hay để học:** mở bằng đối lập rất rõ (2,4 GB bị gạch chéo → 13 MB), mỗi phần chỉ có một câu chốt ngắn dưới 8 từ.
- **Điểm cần lưu ý:** chữ phụ trong thẻ rất nhỏ và nhiều thuật ngữ tiếng Anh, người mới khó theo; 9 phần trong một phút khá dày.
