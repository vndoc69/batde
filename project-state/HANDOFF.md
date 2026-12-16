# HANDOFF — Bắt dê / Gọi tên học sinh

Brand Shell dùng CSS/JS trung tâm tại `https://net-chu.vndoc.edu.vn/brand/v1/`. Chỉ phần chrome thương hiệu thay đổi; logic trò chơi và dữ liệu lớp không đổi. Production đã được kiểm tra ngày 05/12/2026.

Nếu cần rollback, revert commit `68daf3e...` về `932c1c7...`; không xóa localStorage.

## 16/12/2026 — Deep link cho bảy trò

Chuẩn bị trên nhánh `feat/batde-game-deep-links`, chưa đưa lên production. Slug và link cùng hướng dẫn rollback nằm ở [docs/game-links-and-rollback.md](../docs/game-links-and-rollback.md). Checkpoint đầy đủ trước sửa: `backup/batde-before-game-links-20261216`, commit `d05e4be87efd9c53f0b4729189aae347e066afe7`. Worker production trước thay đổi: `3cbe5028-403a-46c0-9c6c-209fb7c01d2d`. Sau khi có preview, QA đủ bảy trò từ query URL, sau đó kiểm tra hub gốc, lưu lớp, danh sách và các thao tác chơi; không xóa localStorage. Cổng iTeachers chưa cập nhật vì chưa tìm thấy repo hoặc hosting nguồn trong kết nối hiện tại.
