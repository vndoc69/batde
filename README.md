# 🐐 Bịt mắt bắt dê

Trò chơi gọi tên ngẫu nhiên trong lớp học. Thầy cô bịt mắt đuổi bắt, bắt được bạn nào bạn đó lên bảng.
Trang web tĩnh một file, không cần build, không cần máy chủ.

```
batde/
├── docs/index.html   ← toàn bộ trò chơi
├── wrangler.jsonc    ← cấu hình Cloudflare Workers
└── README.md
```

## 1. Đưa code lên GitHub

1. Vào github.com → **New repository** → đặt tên `batde` → **Create**.
2. Bấm **uploading an existing file**, kéo cả thư mục `docs`, `wrangler.jsonc`, `README.md` vào → **Commit changes**.

## 2. Triển khai lên Cloudflare (chọn một cách)

### Cách A: Workers (Cloudflare khuyến nghị cho dự án mới)
1. Đăng nhập dash.cloudflare.com → **Workers & Pages** → **Create** → **Import a repository**.
2. Chọn repo `batde`, tên dự án `batde`.
3. Build command: để trống. Deploy command: `npx wrangler deploy`. → **Deploy**.
4. Địa chỉ có dạng `batde.<tên-tài-khoản>.workers.dev`.

### Cách B: Pages (nếu dashboard vẫn cho tạo)
1. **Workers & Pages** → **Create** → **Pages** → **Connect to Git** → chọn repo `batde`.
2. Build command: để trống. Build output directory: `docs`. → **Save and Deploy**.
3. Địa chỉ có dạng `batde.pages.dev` (ngắn nhất).

Từ đó, mỗi lần sửa `docs/index.html` trên GitHub, Cloudflare tự cập nhật.

## 3. Bản dự phòng trên GitHub Pages

Repo → **Settings** → **Pages** → Source: **Deploy from a branch** → Branch `main`, thư mục `/docs` → **Save**.
Địa chỉ: `https://<tên-github>.github.io/batde/`.

## Cách dùng

1. Dán danh sách lớp (mỗi dòng một tên, dán từ Excel được) → **Vào sân chơi**.
2. Bấm **Bịt mắt, bắt dê!** → cô/thầy đuổi theo, bắt được bạn nào thì hiện tên lớn trên màn hình.
3. Tùy chọn: bắt 1 đến 5 bạn mỗi lượt, không gọi lại bạn đã gọi, bật âm thanh, toàn màn hình khi chiếu máy chiếu.

Người trúng được chọn trước bằng `crypto.getRandomValues`, nên mọi học sinh có cơ hội như nhau.
Phần chạy đuổi chỉ là hoạt ảnh để tạo không khí.
