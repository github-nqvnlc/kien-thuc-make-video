# 10 công cụ GitHub để Claude lo mảng mạng xã hội

- **Nguồn:** https://www.facebook.com/share/r/1CgMS7b2xV/
- **Kênh:** Đặng Đình Long · **Đăng:** 31/12/2026 · **Tải về:** 02/01/2027
- **Định dạng:** 1 phút 1 giây, 1080×1920, 30 fps, AV1 + AAC

## Nội dung chính
Ý tưởng: ghép 10 công cụ miễn phí thành một "đội" cho Claude: nghiên cứu, viết bài, dựng video, đăng bài; người dùng chỉ việc duyệt. Video **chỉ nêu tên 5 công cụ**, 5 cái còn lại chỉ nói việc làm và yêu cầu bình luận "SOCIAL" để nhận link.

| Giây | Công cụ | Làm gì (theo video) | Theo repo (xem 02/01/2027) |
|---|---|---|---|
| 10–20 | [Last30Days](https://github.com/mvanhorn/last30days-skill) | Quét Reddit, X, YouTube, TikTok và hơn 15 nguồn để tìm ý tưởng dễ viral | MIT, 89,4K sao. Một số nguồn cần khoá API hoặc đăng nhập, có nguồn tính phí theo lượt |
| 20–26 | [Humanizer](https://github.com/blader/humanizer) | Khâu kiểm tra cuối, sửa bài cho giống người viết | MIT, 86,6K sao. Mô tả là dành cho **văn tiếng Anh** |
| 26–33 | [HyperFrames](https://github.com/heygen-com/hyperframes) | Đưa bản quay vào, cắt đoạn thừa, thêm đồ hoạ động, cảnh minh hoạ, âm thanh, phụ đề | Apache-2.0, 118,4K sao, của HeyGen. Viết bằng HTML rồi xuất MP4; cần Node.js 22.19+ và FFmpeg, hoặc dùng bản web với tài khoản HeyGen miễn phí |
| 33–40 | [Postiz](https://github.com/gitroomhq/postiz-app) | Lên lịch và đăng bài lên nhiều nền tảng | AGPL-3.0, 45,0K sao |
| 40–50 | [Instagram Skill](https://github.com/Jakeschincariol/instagram-agent-skill) | Xem lại bài tuần trước, chỉ ra cái nào hiệu quả, lên kế hoạch tuần sau | MIT, 15,1K sao, 13 skill. Đúng việc này là `/ig-audit` và `/ig-plan` |
| 50–55 | 5 công cụ không nêu tên | Báo xu hướng, nhân bản video viral, cắt ngắn video dài, đồ hoạ động, soi đối thủ | Không có link trong video và chú thích |

**Cài nhanh:**
```
/plugin marketplace add Jakeschincariol/instagram-agent-skill
/plugin install instagram-agent
npx skills add blader/humanizer
```

**Sát với việc làm video nhất:** HyperFrames (dựng), Last30Days (tìm ý tưởng), Instagram Skill với `/ig-reel` (viết hook và kịch bản). Skill Instagram này cũng có trong `../17_san-video-vuot-chuan-bang-claude`.

**Lưu ý:**
- **Instagram Skill không tự đăng bài.** Repo nói rõ nó chỉ viết sẵn để bạn tự đăng, và cảnh báo dùng bot tự đăng, tự bình luận có thể khiến tài khoản bị hạn chế.
- Humanizer viết cho tiếng Anh; chưa rõ dùng cho tiếng Việt tốt tới đâu.
- "Lương 0đ" là phí công cụ. Vẫn tốn gói Claude, và có thể tốn khoá API hoặc máy chủ để chạy Postiz.
- Postiz dùng giấy phép AGPL-3.0: sửa mã rồi cho người khác dùng qua mạng thì phải công bố mã đã sửa.
- Cảnh trang GitHub trong video là hình dựng lại bằng tiếng Việt, không phải ảnh chụp thật; số sao gần khớp thực tế.
- Chưa cài thử công cụ nào và chưa nghe âm thanh; lời đọc lấy từ chữ trên hình.

## Phong cách hình ảnh
- **Nền:** đen có lưới rất mờ; đổi sang xám kem sáng ở mục Humanizer và đoạn kết, tạo nhịp nghỉ cho mắt.
- **Ý tưởng hình ảnh xuyên suốt:** mỗi công cụ là một **thẻ nhân viên** treo dây xanh, ghi vai trò, số sao và "lương 0đ". Dãy 10 thẻ nằm cố định phía dưới, mỗi công cụ được nhắc thì thẻ bay lên rồi về chỗ, bộ đếm tăng "3 / 10 vào đội". Vừa là thanh tiến độ vừa giữ người xem đợi đủ 10.
- **Chữ:** câu đang đọc hiện ở trên cùng theo từng từ, từ mới nhoè rồi rõ, từ cũ mờ sang xám. Từ khoá nằm trong khung chọn xanh có hai chấm ở góc, giống khung chọn trong phần mềm thiết kế.
- **Mỗi công cụ một ẩn dụ riêng:** Last30Days là máy dò sóng radio; Humanizer là ô "Tôi không phải robot"; HyperFrames là cuộn phim bị cắt rồi tách lớp 3D; Postiz là bảng giờ bay ở sân bay lật từ "CHỜ" sang "ĐÃ LÊN"; Instagram Skill là lưới bài tuần trước được khoanh tròn rồi xếp lại.
- **Nhịp:** hook 6 giây, 5 công cụ đầu mỗi cái 6–10 giây, 5 công cụ sau gộp trong 5 giây.
- **Kết:** mô phỏng ô bình luận gõ "SOCIAL", bấm gửi rồi nhận thẻ, người xem thấy rõ phải làm gì.
- **Điểm hay để học:** một ẩn dụ lớn (tuyển đội) giữ cả video, mỗi mục có ẩn dụ nhỏ riêng nên danh sách không bị đều đều.
- **Điểm cần lưu ý:** chữ trên dãy thẻ dưới quá nhỏ để đọc; khoảng 1/5 dưới khung để trống (tránh giao diện Reels).
