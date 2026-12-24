# Săn video vượt chuẩn: tìm ý tưởng video bằng Claude

- **Nguồn:** https://www.facebook.com/share/r/1AMXXz3zB1/
- **Kênh:** HelixStu · **Đăng:** 22/12/2026 · **Tải về:** 24/12/2026
- **Định dạng:** 1 phút 8 giây, 1080×1920, 30 fps, AV1 + AAC

## Nội dung chính
Cách tìm chủ đề khi hết ý tưởng: đừng nhìn tổng lượt xem, hãy tìm video chạy tốt hơn hẳn mức thường ngày của chính kênh đó, rồi nhờ Claude phân tích lý do.

**Công thức:** lượt xem của một video ÷ trung vị lượt xem của kênh. Kết quả **từ 5 đến 10 lần** là "vượt chuẩn", dấu hiệu chủ đề hoặc cách kể chạm đúng người xem. Nhờ vậy kênh nhỏ cũng cho ý tưởng tốt.

| Giây | Phần | Ý chính |
|---|---|---|
| 0–9 | Mở đầu | "Nên làm về chủ đề gì?"; biểu đồ 8 video, một cột vọt lên ×10 |
| 9–21 | Cách tính | Gạch bỏ "Tổng lượt xem", thay bằng công thức trên |
| 21–27 | Công cụ | Bộ skill cho Claude: Instagram agent skill |
| 27–30 | Bước 1 | Chọn 5–10 kênh cùng ngách, kể cả kênh nhỏ |
| 30–37 | Bước 2 | Tìm và phân tích: câu mở đầu, nhịp cắt, cú bất ngờ nằm ở giây thứ mấy |
| 37–44 | Bước 3 | Viết lại theo cách của bạn: giữ cấu trúc, thay toàn bộ câu chuyện, ví dụ, giọng nói. Lấy cảm hứng, không sao chép |
| 44–53 | Bước 4 | Đăng và đo; bài vượt trung vị của chính bạn thành mẫu mới, đưa lại cho Claude |
| 53–61 | Lưu ý | Chủ đề hot không bảo đảm thắng; thời điểm, người xem và cách kể quyết định phần lớn kết quả |
| 61–68 | Kêu gọi | Bình luận để nhận câu lệnh mẫu, lưu lại, theo dõi |

**Câu lệnh hiện trong video (bước 2):**
```
Tìm video vượt chuẩn của 8 kênh này, rồi phân tích vì sao nó chạy
```
Đây chỉ là câu ngắn minh hoạ; câu lệnh mẫu đầy đủ bị khoá, phải bình luận mới nhận được.

**Repo:** https://github.com/Jakeschincariol/instagram-agent-skill
- Xem ngày 24/12/2026: MIT, 14.211 sao. Gồm 13 skill, không cần API key.
- Skill đúng với video là `/ig-viral`: tìm bài đang chạy trong ngách, xếp hạng theo số lần vượt trung vị của từng tài khoản. Liên quan: `/ig-reel` (viết hook và kịch bản), `/ig-audit` (xem lại bài đã đăng).
- Cài trong Claude Code:
  ```
  /plugin marketplace add Jakeschincariol/instagram-agent-skill
  /plugin install instagram-agent
  ```

**Lưu ý:** các kênh, số liệu và ví dụ trong video đều ghi là minh hoạ, không phải kết quả thật. Skill làm cho Instagram; video nói áp dụng cho cả Shorts, TikTok. Chưa cài thử. Lời thoại lấy từ phụ đề trên hình, chưa nghe âm thanh.

## Phong cách hình ảnh
- **Nền:** đen xám có lưới rất mờ, giữ nguyên suốt video. Nội dung nằm trong thẻ xám bo góc, viền mảnh.
- **Màu:** cam đất làm màu nhấn chính; mỗi bước có ô số màu riêng (cam, xanh ngọc, tím, vàng). Nhãn viên thuốc nền trắng.
- **Chữ:** sans đậm cho tiêu đề; serif nghiêng cho tên từng bước, tạo nét riêng; mono cho nhãn nhỏ và số liệu.
- **Phụ đề:** 2–3 từ mỗi lần, đặt giữa khung phía dưới, từ đang đọc đổi cam.
- **Điều hướng:** từ bước 1 có thanh 4 bước ở trên cùng, bước hiện tại tô cam, người xem luôn biết đang ở đâu.
- **Nhân vật:** linh vật khối vuông màu cam góc trên trái, đổi nét mặt theo đoạn; logo kênh góc trên phải.
- **Chuyển động:** thẻ hiện dần từ dưới lên, cột biểu đồ mọc cao, câu lệnh gõ từng chữ, nhãn bật ra theo lời đọc. Không có cảnh quay thật.
- **Điểm hay để học:** một hình ảnh lặp lại xuyên suốt (cột cam vọt khỏi hàng cột xám) từ mở đầu tới lưu ý cuối, nên khái niệm rất dễ nhớ. Số liệu giả định đều ghi rõ "minh hoạ".
- **Điểm cần lưu ý:** chữ trong thẻ và ảnh chụp README nhỏ, khó đọc trên điện thoại; nhiều khoảng trống giữa thẻ và phụ đề.
