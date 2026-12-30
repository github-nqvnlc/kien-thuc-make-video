# Biến Google Sheet thành bot AI trả lời khách trên Zalo (bộ ảnh)

- **Nguồn:** https://www.facebook.com/share/p/1cC2GooETp
- **Kênh:** Nguyễn Phước Vĩnh Hưng (Facebook), thương hiệu trên ảnh là SUNEXT AI · **Đăng:** 28/12/2026 · **Tải về:** 30/12/2026
- **Định dạng:** bài đăng ảnh, 8 ảnh JPEG 1080×1080; `anh-01` tổng quan, `anh-02`…`anh-07` = Bước 1…6, `anh-08` giám sát chi phí

Bài không có video. Chữ của bài: "Biến Google Sheet thành Bot AI trên Zalo. Trực 24/7. Không cần thuê hosting/VPS. Chi tiết"

## Nội dung chính
Hướng dẫn làm bot Zalo tự trả lời khách theo bảng giá trong Google Sheet, không cần VPS hay n8n.

**Luồng chạy:** khách nhắn Zalo → webhook Apps Script đọc Sheet → OpenAI `gpt-4o-mini` soạn câu trả lời → gửi lại Zalo và ghi vào tab `LichSuChat`.

| Bước | Thời gian (theo bài) | Việc cần làm |
|---|---|---|
| 1. Tạo Zalo Bot, lấy token | 2 phút | Vào `bot.zaloplatforms.com` → Bắt đầu ngay → gói Basic miễn phí. Mở `chat.zalo.me`, vào cuộc trò chuyện của tài khoản bot để nhận Bot Token |
| 2. Dựng Google Sheet 3 tab | 3 phút | `TriThuc_BangGia` (danh mục, sản phẩm, giá, ưu đãi, trạng thái; bot chỉ đọc dòng đang bán), `CauHinh` (model, lời nhắc vai trò, nhiệt độ 0,3), `LichSuChat` (chỉ cần dòng tiêu đề) |
| 3. Dán mã vào Apps Script | 2 phút | Tiện ích → Apps Script → dán vào `Mã.gs` → Lưu |
| 4. Triển khai ứng dụng web | 2 phút | Triển khai → Tùy chọn triển khai mới → Ứng dụng web; thực thi bằng tên "Tôi", quyền truy cập "Bất kỳ ai"; sao chép URL kết thúc bằng `/exec` |
| 5. Khoá key, bật webhook | 2 phút | Dán URL vào ô B6, OpenAI key vào B7, Bot Token vào B8. Menu "Zalo AI Bot" → 1. Khoá bảo mật → 2. Kích hoạt webhook. B5 phải báo đã kết nối |
| 6. Nhắn thử, xem log | 2 phút | Hỏi giá, ưu đãi, điều kiện giao hàng; kiểm tra `LichSuChat` |

**Lời nhắc vai trò mẫu (đọc từ `anh-06`):**
```
Bạn là trợ lý tư vấn thân thiện của Sunext Coffee Demo. Chỉ trả lời dựa trên bảng TriThuc_BangGia bằng tiếng Việt tự nhiên, ngắn gọn tối đa 5 dòng, ghi rõ giá và ưu đãi nếu có. Nếu khách hỏi ngoài bảng dữ liệu, mời khách để lại số điện thoại để nhân viên hỗ trợ.
```

**Ba nguyên tắc bài nêu:**
- Chọn `gpt-4o-mini` vì rẻ và nhanh trong lần thử ngày 28/12/2026 của tác giả.
- Không ghi key hay token trong mã; chuyển sang Script Properties rồi xoá khỏi bảng tính.
- Đổi giá chỉ cần sửa dòng trong Sheet, không đụng code, không triển khai lại.

**Chi phí theo bài:** khoảng 3đ mỗi tin (đo 616 và 569 token), 1.000 tin khoảng 3.000đ. Gói Basic của Zalo Bot: tối đa 3 bot, 50 người dùng mỗi bot, 3.000 tin mỗi tháng.

**Lưu ý:**
- **Bài không kèm mã nguồn đầy đủ.** Ảnh chỉ hiện khoảng 35 dòng đầu của `Mã.gs`; ảnh nhắc nút "Copy Prompt" nhưng nút đó không có trên Facebook, người đọc phải bình luận xin.
- Giới hạn 50 người dùng mỗi bot hợp để thử hoặc nhóm nhỏ, chưa đủ cho cửa hàng đông khách.
- URL webhook mở cho "Bất kỳ ai", nên mã cần kiểm tra yêu cầu có đúng từ Zalo không. Tin nhắn của khách được gửi sang OpenAI và lưu trong Sheet; nên báo khách và giới hạn người xem Sheet.
- Chưa dựng thử. Giá và giới hạn lấy từ ảnh, chưa đối chiếu với trang của Zalo và OpenAI.

## Phong cách hình ảnh
- Carousel vuông 1:1, nền trắng có quầng tím và cam rất nhạt ở góc; hai màu nhấn tím và cam dùng xuyên suốt.
- Đầu ảnh: nhãn nhỏ in hoa màu tím "BƯỚC 1 / 6 · …", logo góc phải. Tiêu đề serif đậm, cụm từ khoá tô tím; một dòng phụ xám.
- Thân ảnh: 2–3 thẻ chỉ dẫn đánh số tròn, tên nút và tên ô nằm trong nhãn tím như phím bấm; bên dưới là ảnh chụp màn hình thật trong khung cửa sổ.
- **Điểm hay để học:** chú thích ngay trên ảnh chụp bằng viền sáng, mũi tên và nhãn đen đánh số theo thứ tự thao tác; thông tin riêng (token, email, tên khách) đều được làm mờ. Ảnh đầu là bảng tóm tắt thời gian, chi phí, thành phẩm từng bước nên người xem biết trước sẽ nhận được gì.
- Chân ảnh: gạch chuyển tím sang cam, một câu mẹo hoặc lưu ý, tên thương hiệu.
- Điểm cần lưu ý: ảnh chụp màn hình ngang đặt trong khung cao nên thừa nhiều viền đen, chữ trong ảnh chụp ở bước 1, 2, 4 quá nhỏ để đọc trên điện thoại.
