# Vork — engine 3D và VFX cho AI agent, không cần Blender

- **Nguồn:** https://www.facebook.com/share/r/1VcdW8HgMD/ (reel 1542198491131364)
- **Kênh:** AI Powers VN · **Đăng:** 11/12/2026 · **Tải về:** 11/12/2026
- **Định dạng:** 28 giây, 1080×1920, AV1 (~30 fps)

## Nội dung chính
Giới thiệu repo **voyager-so/vork** ("Headless 3D and VFX engine for agents. Research preview.", ~1.6K sao, 134 fork):
- Agent viết cả cảnh bằng code (shader, vật liệu, camera, vật lý), vork render trên GPU; API lõi gói trong khoảng 2.500 token.
- Viết bằng Rust + Slang, chạy trên Vulkan và Metal (Linux, Windows, macOS); không có GPU thì render trên cloud của Voyager (vork cloud).
- Demo "một triệu con chim, mỗi con một đường bay": 192 khung hình 1080p render trong 97 giây trên một NVIDIA L4; Blender EEVEE ước tính 13–18 phút.
- Tốc độ theo README: nhanh hơn EEVEE 1.1–2.3 lần với ảnh tĩnh/phim mặc định, khoảng 8–11 lần với cảnh đàn chim. Caption của reel chỉ nêu con số "nhanh hơn tới 11 lần".
- Cách dùng cho agent: cài vork, rồi `vork init my-shot` → đọc `vork help` → render bản xem trước, xem ảnh, chỉnh camera và ánh sáng trước khi render chất lượng cuối.
- Có trên npm và PyPI (v0.6.0). Link: github.com/voyager-so/vork · voyager.so/vork

## Phong cách hình ảnh
- Video không có người dẫn: quay màn hình trang GitHub và README, cuộn dần từ trên xuống.
- Trang web đặt trong một cửa sổ ứng dụng tối màu, nằm giữa nền giấy kẻ ô màu đỏ gạch.
- Có đoạn chèn video demo đàn chim trong README.
- Khung hình không có phụ đề. Watermark "facebook.com/bacthaychip" chạy chéo, khác tên trang đăng (AI Powers VN), có thể là video đăng lại.
