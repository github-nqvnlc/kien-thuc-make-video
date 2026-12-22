# deslop-please — linter soi cấu trúc code do AI viết

- **Nguồn:** https://www.facebook.com/share/r/1D4dcssK2L/ (reel 2642668376161482)
- **Kênh:** Nghiền AI · **Đăng:** 20/12/2026 · **Tải về:** 21/12/2026
- **Định dạng:** 59 giây, 1080×1920, AV1

## Nội dung chính
Vấn đề đặt ra: code AI viết chạy được nhưng càng sửa càng rối. Giới thiệu repo **deterministic-machines/deslop-please** (viết bằng Rust, giấy phép MIT, 1.7K sao sau khoảng 2 tuần).
- **Làm gì:** chỉ ra chỗ code rối về cấu trúc, không tự sửa. Bạn hoặc agent sửa theo gợi ý.
- **Ý tưởng gốc:** sách "A Philosophy of Software Design" của John Ousterhout: mô-đun sâu, giao diện hẹp.
- **Các lỗi được nêu:**
  - `field-leak`: nhiều nơi đụng thẳng vào dữ liệu bên trong. Cách sửa: đi qua vài hàm (`push()`, `pop()`, `backlog()`).
  - `shallow-module`: mô-đun để lộ quá nhiều hàm. Ví dụ từ lộ 9/15 hàm xuống còn 3/15.
  - `module-cycle`: các mô-đun phụ thuộc vòng vào nhau.
  - `time-in-test`: bài test phải ngủ chờ giờ.
- **Ngôn ngữ:** Rust, TypeScript, JavaScript, Go, Python.
- **Dùng với agent:** thêm vài dòng vào `AGENTS.md`, yêu cầu chạy `deslop-please` và sửa lỗi tận gốc, không sửa đối phó để che lỗi.
- **Cài:** `cargo install deslop-please`
- Link: github.com/deterministic-machines/deslop-please

Số sao, giấy phép và tính năng lấy theo video, chưa kiểm tra trên GitHub.

## Phong cách hình ảnh
- Nền xanh đen gần như đen, hạt sáng mờ trôi nhẹ, quầng sáng phía sau đổi màu theo cảnh. Logo kênh cố định ở góc trên phải.
- **Bố cục lặp lại ở hầu hết các cảnh:** nhãn nhỏ in hoa → tiêu đề lớn 1–2 dòng, từ khoá tô gradient → một hình minh hoạ → phụ đề.
- **Màu mang nghĩa:** đỏ/cam = lỗi, xanh lá = cách sửa, tím = ý tưởng và phần cho agent, vàng = "còn nữa".
- **Hook:** các file `api.ts`, `db.ts`, `utils.ts`… nối nhau bằng dây đỏ, dây tăng dần thành mớ rối.
- **Cặp Before/After:** cùng một sơ đồ, cùng vị trí, chỉ đổi màu và số mũi tên nên thấy khác biệt ngay.
- **Ghi nguồn cho hình:** "* Minh hoạ", "Sơ đồ chính thức trong repo", "Trích đoạn gợi ý trong README".
- Phụ đề một dòng ở khoảng 85% chiều cao, chữ trắng đậm, từ đang đọc có nền cam.
- Kết: "Lưu lại & chạy thử!" kèm lệnh cài, rồi câu hỏi mời bình luận "Dự án của bạn sẽ báo bao nhiêu lỗi?" và nút đăng ký. Màn hình kết đứng khoảng 8 giây, hơi dài so với video 59 giây.
