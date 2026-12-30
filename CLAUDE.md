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
  - Không đưa ID, ngày tháng, tên nền tảng hay số view vào tên (những thứ đó nằm trong `README.md`).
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
| `README.md` | Ghi chú theo mẫu bên dưới (GitHub tự hiện khi mở folder) |

### Mẫu `README.md`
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

## Mục lục ở `README.md` gốc

`README.md` ở thư mục gốc là trang giới thiệu repo kèm mục lục. Mỗi lần lưu bài mới, cập nhật mục lục **trong cùng commit** với folder đó:
- **"Tìm theo chủ đề":** thêm đúng một dòng vào bảng hợp nhất, theo thứ tự số: `| [NN_<ten>](source-video/NN_<ten>) | <mô tả ngắn một dòng> |`. Bộ ảnh thì ghi thêm "(bộ ảnh)". Chỉ tạo nhóm mới khi không nhóm nào hợp.
- **"Tìm theo phong cách hình ảnh":** thêm link `[NN](source-video/NN_<ten>)` vào dòng hợp với ghi chú, chỉ khi bài đáng làm mẫu; không bắt buộc.
- Đổi tên hoặc xoá folder: sửa hoặc bỏ mọi link tới folder đó trong mục lục.

## Đồng bộ GitHub

Kho này là một repo git. Remote `origin` là https://github.com/github-nqvnlc/kien-thuc-make-video (private, nhánh `main`).

**Mỗi lần người dùng gửi link:** tải → xem → đổi tên folder `NN_<ten>` → viết `README.md` → thêm vào mục lục ở `README.md` gốc → **commit và push ngay**, không cần hỏi lại.
```
git add source-video/NN_<ten> README.md
git commit -m "Thêm NN_<ten>: <tiêu đề ngắn của video>"
git push
```
- Mỗi link một commit. Chỉ `git add` folder vừa tạo và `README.md` gốc (không dùng `git add -A`, để không đẩy nhầm file khác đang làm dở).
- Sửa quy ước (`CLAUDE.md`, `gemini.md`) hoặc sửa ghi chú cũ: commit riêng với message nói rõ đã sửa gì, rồi push.
- Commit message viết tiếng Việt, không thêm dòng ghi công (attribution, `Co-authored-by`).
- Trước khi commit: không file nào được vượt 100 MB (GitHub từ chối). Nếu có, báo người dùng; không tự cài Git LFS, không tự cắt hay nén video.
- Push bị từ chối vì remote có commit mới: `git pull --rebase` rồi push lại. Lỗi khác: báo người dùng. Không `--force`, không đổi remote.
- Push qua HTTPS bằng đăng nhập của `gh` (đã cấu hình riêng trong `.git/config` của repo này).
- Khi cả repo gần 1 GB (giới hạn GitHub khuyến nghị), báo người dùng để chọn cách lưu khác.

## Quy tắc cho từng agent
`CLAUDE.md` (Claude Code) và `GEMINI.md` (Gemini CLI, Google Antigravity) có **nội dung giống hệt nhau**: sửa một file thì chép y hệt sang file kia, rồi commit cả hai. Antigravity tự nạp `GEMINI.md` ở thư mục gốc workspace và luôn áp dụng (không cần frontmatter), nên phải mở đúng folder `kien-thuc-make-video` làm workspace.
