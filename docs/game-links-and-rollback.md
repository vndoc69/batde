# Gọi tên vui — link trò chơi và quay lui

Các trò dùng chung ứng dụng tĩnh và trạng thái lớp ở localStorage. Link có query `game` mở sẵn trò tương ứng; link gốc không có query tiếp tục mở hub như trước.

| Trò | Link |
|---|---|
| Bịt mắt bắt dê | [Mở trò](https://batde.vndoc.edu.vn/?game=goat) |
| Nông trại rượt bắt | [Mở trò](https://batde.vndoc.edu.vn/?game=farm) |
| Bắn trứng khủng long | [Mở trò](https://batde.vndoc.edu.vn/?game=egg) |
| Pháo hoa gọi tên | [Mở trò](https://batde.vndoc.edu.vn/?game=fire) |
| Lật thẻ bí mật | [Mở trò](https://batde.vndoc.edu.vn/?game=cards) |
| Đua vịt | [Mở trò](https://batde.vndoc.edu.vn/?game=duck) |
| Kéo co Giáng sinh | [Mở trò](https://batde.vndoc.edu.vn/?game=tug) |

Khi giáo viên chọn một trò khác trong hub, query được cập nhật bằng `history.replaceState`, không tải lại trang. Mọi game logic, tên tham số localStorage, cấu trúc assets và luồng chơi giữ nguyên.

## Quay lui

- Bản mã trước thay đổi được giữ ở nhánh [backup/batde-before-game-links](https://github.com/vndoc69/batde/tree/backup/batde-before-game-links-20261216), trỏ đến commit `d05e4be87efd9c53f0b4729189aae347e066afe7`.
- Mã có deep link đã được merge vào `main` tại commit `b8034fb3f5e9c4314c1c5662e66649a46124a981`.
- Worker production đang phục vụ phiên bản `3efdee2f-91c6-4cc2-b52f-091a6dfdb0ac` (100%). Để quay về bản cũ trong Cloudflare, chuyển traffic về phiên bản `3cbe5028-403a-46c0-9c6c-209fb7c01d2d` (100%), hoặc triển khai lại nhánh backup. Không xóa dữ liệu localStorage của giáo viên.
- Trigger build production hiện theo dõi nhánh `main`, dùng `npx wrangler deploy` và có tên `batde`. Một lần build thủ công sau đó dừng với lỗi Wrangler yêu cầu tên Worker trong `wrangler.jsonc` khớp; lần lỗi này không thay đổi version đang chạy.
- Việc thêm các thẻ con vào iTeachers là thay đổi riêng của cổng iTeachers; không nằm trong Worker/repo này.

Trạng thái tại 16/12/2026: deep link đã hiện diện trên production. Đã xác nhận trực tiếp `?game=fire` mở chế độ Pháo hoa trên domain production; cả bảy chế độ và luồng bắt đầu trò chơi đã được kiểm tra trên preview. Link gốc tiếp tục mở hub.
