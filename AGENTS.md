# UnityFx

Mục tiêu chính là tạo FX 2D cho Roblox. Ưu tiên Anime, Cartoon, Stylized và HandDrawn theo yêu cầu từng hiệu ứng.

## Tìm và tạo FX

1. Tìm trước trong `Assets/VFX/2D/<Style>/<Loại FX>/<Nguồn>/`. Ví dụ, với kiếm chém Stylized, xem `Assets/VFX/2D/Stylized/Slash/`. Lọc theo đường dẫn, tên và label trước khi đọc nội dung prefab.
2. Nếu chưa có mẫu 2D phù hợp, tìm trong `Assets/VFX/3D/` theo cùng cấu trúc. Dùng làm tham khảo hình dáng, timing, chuyển động và cách phối lớp để tạo FX 2D mới.
3. Dùng chung texture, material, mesh và shader trong `Assets/Art/`. Kiểm tra thư mục theo phong cách và `Shared`. Giữ nguyên bộ AllIn1VfxToolkit khi sắp xếp thư viện.
4. Khi cần xuất Roblox, kiểm tra hiệu ứng bằng camera trực giao, bake flipbook PNG nền trong suốt vào `Output/Roblox/<Loại FX>/` và xem lại các frame.

## Phân loại prefab

- Dùng `Assets/VFX/<2D hoặc 3D>/<Style>/<Loại FX>/<Nguồn>/`. Gắn đúng một label chiều là `2D` hoặc `3D`, giữ các label phong cách, loại FX và nguồn.
- `2D` gồm sprite, flipbook hoặc particle chạy trên mặt phẳng XY. Có thể dùng độ lệch Z nhỏ cố định để xếp lớp.
- `3D` gồm hiệu ứng cần chiều sâu, mesh không gian, chuyển động theo Z, vật lý 3D hoặc góc nhìn đặc thù. Nếu một lớp cần không gian 3D, xếp cả prefab vào 3D. Kiểm tra các trường hợp chưa rõ bằng mô phỏng và xem từ nhiều góc.
- Phân loại theo cách prefab gốc hoạt động. Một bản bake 2D có thể dùng prefab nguồn 3D. `Flipbook` chỉ mô tả kỹ thuật lưu frame.
- Khi di chuyển, giữ GUID trong `.meta`, kiểm tra liên kết và thử tìm bằng label trong Unity. Giữ phần thừa của pack gốc cho người dùng tự dọn.
