# CURRENT — Bắt dê / Gọi tên học sinh

Cập nhật 05/12/2026. Production: https://batde.vndoc.edu.vn/

Brand Shell VnDoc đã được gắn ở commit `68daf3e784858e8233a30ae7217c49c792a28dc6`. Live QA xác nhận header hiển thị, không tràn ngang và chức năng trò chơi vẫn tải. Danh mục không có `tools.vndoc.edu.vn` hoặc Trường Làng.

Rollback giao diện: khôi phục cây mã tại `932c1c7e545ebda423ca0355cfde5754fcf93227`; không xóa dữ liệu localStorage của giáo viên.

## 16/12/2026 — Deep link cho 7 trò (đang chuẩn bị)

- Nhánh `feat/batde-game-deep-links`: query `?game=goat|farm|egg|fire|cards|duck|tug` chọn trò ngay khi mở; hub gốc không đổi. Khi đổi trò trong hub, query cập nhật mà không reload.
- Chưa triển khai production, chưa kiểm chứng live các deep link. Chờ PR/preview rồi QA bảy game và hub hiện tại.
- Rollback branch: `backup/batde-before-game-links-20261216` tại production commit `d05e4be87efd9c53f0b4729189aae347e066afe7`; bản Worker trước thay đổi `3cbe5028-403a-46c0-9c6c-209fb7c01d2d`.
- Bảng link và hướng dẫn quay lui: [game-links-and-rollback.md](../docs/game-links-and-rollback.md). Phần đưa bảy thẻ vào iTeachers còn chờ quyền truy cập repo/hosting nguồn của cổng.
