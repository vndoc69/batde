# Gọi tên vui — link trò chơi và quay lui

Các trò dùng chung ứng dụng tĩnh và trạng thái lớp ở localStorage. Link có query `game` mở sẵn trò tương ứng; link gốc không có query tiếp tục mở hub như trước.

| Trò | Link |
|---|---|
| Bịt mắt bắt dê | `https://batde.vndoc.edu.vn/?game=goat` |
| Nông trại rượt bắt | `https://batde.vndoc.edu.vn/?game=farm` |
| Bắn trứng khủng long | `https://batde.vndoc.edu.vn/?game=egg` |
| Pháo hoa gọi tên | `https://batde.vndoc.edu.vn/?game=fire` |
| Lật thẻ bí mật | `https://batde.vndoc.edu.vn/?game=cards` |
| Đua vịt | `https://batde.vndoc.edu.vn/?game=duck` |
| Kéo co Giáng sinh | `https://batde.vndoc.edu.vn/?game=tug` |

Khi giáo viên chọn một trò khác trong hub, query được cập nhật bằng `history.replaceState`, không tải lại trang. Mọi game logic, tên tham số localStorage, cấu trúc assets và luồng chơi giữ nguyên.

## Quay lui

- Trạng thái trước thay đổi được giữ ở nhánh `backup/batde-before-game-links-20261216`, trỏ đúng commit production `d05e4be87efd9c53f0b4729189aae347e066afe7`.
- Bản triển khai nằm ở nhánh `feat/batde-game-deep-links`, commit mở đầu `9070f7aaca6ccaa24b8756efaf2a350a2d1e1999`.
- Nếu đã phát hành và cần quay lại, chọn phiên bản Worker trước đó `3cbe5028-403a-46c0-9c6c-209fb7c01d2d` trong Cloudflare hoặc triển khai lại nhánh backup. Không xóa dữ liệu localStorage của giáo viên.
- Việc thêm các thẻ con vào iTeachers là thay đổi riêng của cổng iTeachers; không nằm trong Worker/repo này.

Trạng thái tại 16/12/2026: chỉ chuẩn bị thay đổi trên nhánh; chưa triển khai lên production. Kiểm tra live cần xác nhận cả bảy query mở đúng game và luồng hub cũ vẫn nguyên vẹn.