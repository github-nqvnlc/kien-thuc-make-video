# 5 skill Claude và 1 master prompt làm video kể chuyện Roblox như Rô Tới Chơi

- **Nguồn:** https://www.facebook.com/share/r/19v6e8r9nv/ (reel 1855637812308380)
- **Kênh:** 1001 mẹo dùng Claude AI · **Đăng:** 10/12/2026 · **Tải về:** 11/12/2026
- **Định dạng:** 60 giây, 1080×1920, AV1 (30 fps)

## Nội dung chính
Mở đầu bằng so sánh tạo tò mò giữa **Thỏ Bảy Màu** (hơn 5 năm, cả một ekip, 400 triệu view) và kênh kể chuyện Roblox **Rô Tới Chơi** (`@rotoichoi` — hơn 1 tháng, 1 người duy nhất, 670 triệu view; không lộ mặt, không ekip, không biết vẽ; câu mở đầu thương hiệu *"Ở thị trấn này..."*; ví dụ video *"Quả bóng nằm sau hàng rào"* đạt 11,2 triệu view, trung bình 2,28 triệu view/video, ước tính ~140 triệu/tháng).

Video chia quy trình làm kênh tương tự thành **2 phần**:

1. **Bộ 5 skill / công cụ dựng video Roblox bằng Claude:**
   - **Blocky StoryKit** (`Skill · Claude Code`): biến kịch bản thành cảnh Roblox ngay trong Roblox Studio (minh họa có trích dẫn tutorial của kênh YouTube *The Gentleminh*).
   - **robloxstudio-mcp** (`MCP · Miễn phí`, ~357 sao GitHub): cho phép Claude tự điều khiển Roblox Studio thay người dùng qua MCP mà không cần thao tác tay.
   - **Blender MCP** (`MCP · Blender`, ~37.500 sao GitHub): dựng cảnh và làm hoạt hình bằng Blender cho chuyển động mượt như phim.
   - **rblx-animates** (`Kit trọn gói A–Z`): bộ quy trình 4 bước `Kịch bản → Giọng → Animate → Render`, thiết kế sẵn theo đúng format *"Ở thị trấn này..."* và có tập mẫu để đối chiếu.
   - **animate-roblox-characters** (`Skill · Animate Rig`): animate rig R6/R15 giúp nhân vật biết đi và biểu cảm như người thật.
   - **Giọng kể (TTS — chọn 1 trong 2):** **ElevenLabs** (trả phí, sát chất giọng Rô nhất) hoặc **VieNeu / VieNeu-TTS** (miễn phí 100%, TTS tiếng Việt chạy local).

2. **Kịch bản — Master Prompt:**
   - Nhấn mạnh khâu dựng chỉ là một nửa, nửa còn lại quyết định view là kịch bản.
   - Công thức chia hồi của Master Prompt cho video dọc 9:16 kiểu *"Ở thế giới này..."*: **Hook gây sốc** (lấy từ cao trào cuối truyện) → **Luật thế giới kỳ lạ** → **Leo thang & Cú twist** → **Kết ám ảnh**.
   - **Lưu ý / CTA:** Video làm mờ phần thân Master Prompt, kêu gọi comment `"PROMPT"` để nhận nguyên văn và comment *"luật thế giới"* muốn xem (ý tưởng nhiều tim nhất sẽ được dựng video mẫu), kèm lời kêu gọi follow series *"mỗi ngày 1 mẹo dùng Claude AI"*.

## Phong cách hình ảnh
- **Nền và bảng màu:** Nền giấy kẻ ô vuông màu kem sáng cố định xuyên suốt video. Chữ chính đen đậm, màu nhấn chủ đạo là **cam đất / cam san hô** (dùng cho số thứ tự, từ khóa nổi bật, áo hoodie nhân vật, thanh tiến trình và nút bấm), kết hợp điểm xuyết xanh dương, xanh lá, đỏ và đen cho các nhãn phân loại.
- **Bố cục dọc 3 tầng rõ ràng:**
  - *Tầng trên (~45%):* Các thẻ UI trắng bo góc đổ bóng mềm và khung cửa sổ kiểu macOS trình bày từng ý: thẻ so sánh view (có số đếm nhảy động, huy hiệu `VS`, tem `VƯỢT!`), thẻ 5 công cụ đánh số `01–05` kèm ảnh/GIF preview thu nhỏ, thẻ so sánh 2 cột có sóng âm động, thẻ prompt làm mờ phần chi tiết và ô nhập comment mô phỏng.
  - *Tầng giữa (~20%):* Phụ đề tiếng Việt font sans-serif đậm, căn giữa, tô màu cam đúng từ khóa nhấn theo nhịp đọc.
  - *Tầng dưới (~35%):* Nhân vật minh họa 2D chibi/doodle (chàng trai đeo kính, mặc hoodie cam, viền nét đen) thay đổi tư thế và biểu cảm liên tục theo lời dẫn (suy nghĩ `?`, bất ngờ `!!`, chỉ tay, đẩy kính, soi kính lúp, thì thầm `psst...`, bóng đèn ý tưởng, thả tim, cầm bảng *"Đến lượt bạn!"*).
- **Chuyển cảnh & nhịp dựng:** Nền ô ly đứng yên, các thẻ UI phía trên trượt/đổi dứt khoát theo từng mục kèm chuyển động nhỏ (đếm số, sóng âm, gõ chữ, thả tim nhảy số), giữ nhịp nhanh gọn trọn vẹn trong 60 giây.
