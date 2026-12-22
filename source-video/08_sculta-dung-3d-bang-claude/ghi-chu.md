# Sculta (tên cũ Forma) — Blender 1 MB cho AI agent, dựng 3D bằng Claude Code

- **Nguồn:** https://www.facebook.com/share/r/19yFtzZi2t/ (reel 1874790630504050)
- **Kênh:** AI Powers VN · **Đăng:** 10/12/2026 · **Tải về:** 11/12/2026
- **Định dạng:** 39 giây, 1080×1920, AV1

## Nội dung chính
Giới thiệu repo **wrong-nebula/sculta**, theo caption là tên mới của Forma (xem `../02_repo-forma-ai-ve-3d`): "A 1.2 MB pure-Rust rewrite of headless Blender built for AI agents". Trong video repo có 10.2K sao, 802 fork.
- **Dung lượng:** Blender 953 MB, Sculta khoảng 1 MB (repo ghi 1.2 MB).
- **Tốc độ (khởi động lạnh + xuất file):** Blender 1.306,8 ms, Sculta 15,3 ms. Trong lúc Blender làm xong 1 vật thể, Sculta làm được 85. Caption làm tròn thành "gần 90 lần".
- **Bài thử với claude-haiku-5.5** (6 bài, tác giả repo tự làm): dùng Blender qua 4/6 bài ngay lần đầu, dùng Sculta qua 6/6. Các bài: tấm mặt bích, ống chữ T, hộp điện tử vát cạnh, đai ốc lục giác, cốc có quai, bát chân đế.
- **Ví dụ:** gõ "a coffee mug with a handle", agent viết hình khối bằng code qua `sculta · eval` và xuất ra `mug.glb` 15,4 KB.
- **Cài đặt:** dán vào Claude Code câu lệnh bảo nó tải `docs/agent-setup.md` từ repo, đọc hết rồi tự cài. Claude chạy `npx -y sculta-3d --version`, thêm sculta vào cấu hình MCP, sau đó gõ "make a hex nut" là dùng được. Nên tự đọc file này trước khi dán, vì agent sẽ làm theo những gì file viết.
- Link: github.com/wrong-nebula/sculta

## Phong cách hình ảnh
- Nền giấy kẻ ô đỏ gạch, một khung dọc ở giữa, nền đen và trắng xen kẽ. Cùng kiểu nền và cùng watermark "facebook.com/bacthaychip" với `../07_vork-3d-vfx-cho-agent`.
- **Hook 3 giây đầu:** bức tường 953 khối lập phương (1 khối = 1 MB) mang logo Blender đổ sập, số MB chạy lùi về khoảng 1.
- Biến số liệu thành hình: lưới vật thể 3D đầy dần theo bộ đếm "85 builds"; điểm 4/6 chữ đen đổi sang 6/6 xanh lá, bài đạt có gạch chân xanh.
- Terminal Claude Code gõ từng ký tự, vật thể 3D hiện ra ngay bên dưới.
- Chữ chạy tiếng Anh ở mép trên, từ khoá được đóng khung hoặc gạch chân xanh dương. Phần chữ này bị khung cắt mất một phần.
- Kết bằng câu "What would you build with Claude?" và logo Magic.Mac, nên có thể là video của Magic.Mac được đăng lại.
