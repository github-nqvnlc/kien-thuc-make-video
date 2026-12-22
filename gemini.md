# kien-thuc-make-video

Kho tư liệu tham khảo để làm video: các video/bài đăng tải về từ mạng xã hội, kèm ghi chú nội dung và phong cách.

## Quy ước lưu video tải về (`source-video/`)

Mỗi video (hoặc mỗi bài đăng ảnh) tải về nằm trong **một folder riêng** trong `source-video/`.

### Tên folder: `NN_<ten>`
- **`NN`** là số thứ tự 2 chữ số theo thứ tự tải về (`01`, `02`, …), nối với phần tên bằng dấu gạch dưới `_`.
  - Folder mới lấy số lớn nhất đang có + 1.
  - Không đánh lại số cũ, không lấp số trống khi xoá folder.
  - Nếu vượt `99`: đổi cả kho sang 3 chữ số (`001_`…) để vẫn sắp xếp đúng.
- **`<ten>`** ngắn gọn, nói đúng nội dung chính của video: tên công cụ/repo hoặc chủ đề.
  - Chữ thường, tiếng Việt **không dấu**, nối bằng gạch ngang (`-`), 2–5 từ, tối đa ~40 ký tự.
  - Không đưa ID, ngày tháng, tên nền tảng hay số view vào tên (những thứ đó nằm trong `ghi-chu.md`).
  - Trùng `<ten>` với folder đã có → thêm hậu tố `-2`, `-3`.
- Ví dụ: `01_5-prompt-viet-kich-ban-video`, `03_toonflow-lam-phim-ai`, `13_explainer-video-100-phong-cach`.
- Khi ghi chú nhắc tới folder khác, ghi đủ tên có số (vd. `../02_repo-forma-ai-ve-3d`).

### File trong folder
File đặt theo `<ten>`, **không** có số thứ tự. Vd. folder `03_toonflow-lam-phim-ai` chứa `toonflow-lam-phim-ai.mp4`.

| File | Nội dung |
|---|---|
| `<ten>.mp4` | Video, chất lượng cao nhất tải được (giữ nguyên codec gốc) |
| `<ten>.info.json` | Metadata do yt-dlp xuất ra |
| `anh-01.jpg`, `anh-02.jpg`… | Thay cho video nếu nguồn là bài đăng ảnh; đánh số theo thứ tự trong bài |
| `ghi-chu.md` | Ghi chú theo mẫu bên dưới |

### Mẫu `ghi-chu.md`
```markdown
# <Tiêu đề ngắn của video>

- **Nguồn:** <link gốc người dùng gửi>
- **Kênh:** <tên kênh/trang> · **Đăng:** <dd/mm/yyyy> · **Tải về:** <dd/mm/yyyy>
- **Định dạng:** <thời lượng>, <rộng×cao>, <codec>

## Nội dung chính
<các ý chính, công cụ/link được nhắc tới, lưu ý video tự nêu>

## Phong cách hình ảnh
<nền, màu nhấn, bố cục, kiểu phụ đề, chuyển cảnh — để tham khảo khi dựng>
```

### Cách tải
- Video: `yt-dlp` (cài qua winget) với ffmpeg của máy, `-f "bv*+ba/b" --merge-output-format mp4 --write-info-json`.
  Tải vào folder tạm, xem nội dung, rồi đổi tên folder thành `NN_<ten>`.
- Bài đăng ảnh Facebook: yt-dlp không lấy được; mở bằng trình duyệt tích hợp, đi qua trình xem ảnh để lấy ảnh cỡ gốc.
