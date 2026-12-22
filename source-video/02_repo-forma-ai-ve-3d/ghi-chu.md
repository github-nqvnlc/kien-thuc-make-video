# Repo wrong-nebula/forma — AI vẽ 3D không cần Blender

- **Nguồn:** https://www.facebook.com/reel/3437034533147444
- **Kênh:** Systems With AI · **Đăng:** 06/12/2026 · **Tải về:** 08/12/2026
- **Định dạng:** 1 phút 48 giây, 1080×1920, AV1

## Nội dung chính
Giới thiệu repo **wrong-nebula/forma** (~9.8K sao, 783 fork) — công cụ cho AI agent tự dựng hình 3D:
- Một file ~1.7 MB thay Blender 953 MB (Blender headless nặng, script bpy dễ lỗi khi agent gọi).
- Khởi động lạnh và xuất GLB trong 15.3 ms — nhanh hơn Blender khoảng 77–89 lần.
- Giảm ~3.49 lần lượng token khi agent sinh code; ăn RAM 6.1 MB (macOS) / 13.5 MB (Linux).
- Có lint và kiểm tra va chạm 3D; render ảnh 4 góc nhìn trong 2.8 ms không cần GPU.
- Xuất GLB chuẩn PBR, STL, OBJ, 3MF; bản vẽ kỹ thuật SVG và nhiều định dạng CAD.
- Chạy thẳng bằng `npx forma-3d` (engine WASM ~0.8 MB); có MCP `forma-3d-mcp` cho Claude Code / Antigravity với 4 công cụ: eval, inspect, tx, export (~900 token).
- Link: github.com/wrong-nebula/forma

## Phong cách hình ảnh
- Giao diện kiểu terminal: nền xanh đen gradient, chữ máy (monospace).
- Tiêu đề chữ xanh lá in hoa; mỗi cảnh mở bằng một dòng lệnh `$ swai …`.
- Số liệu lớn màu vàng có dấu tích; chèn ảnh chụp README; bộ đếm cảnh `[01/15]` góc phải.
- Phụ đề trong thanh dưới, chữ đang đọc tô vàng; URL repo ở chân màn hình.
