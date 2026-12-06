# HSK5 · Luyện tập tổng hợp — Tiếng Trung Hải Yến

Website tĩnh chứa các bài luyện tập tăng cường HSK5 (HSK 标准教程 5 上册), mỗi bài 60 câu / 4 phần / 3 track nghe, chấm tự động cho câu trắc nghiệm và có trợ lý AI nhận xét cho câu tự luận.

## Cấu trúc

- `index.html` — trang chủ, danh sách bài
- `bai-2/` — Bài 2《留串钥匙给父母》+ `audio/HSK5_Bai_2_Track_01..03.mp3`
- `bai-3/` — Bài 3《人生有选择，一切可改变》+ audio
- `bai-4/` — Bài 4《子路背米》+ audio

Mỗi thư mục bài chứa `index.html` (toàn bộ câu hỏi và logic chấm điểm nằm trong file này) và thư mục `audio/`. Bài làm của học sinh lưu bằng localStorage trên trình duyệt, không gửi dữ liệu cá nhân lên máy chủ; nút "Trợ lý AI nhận xét" gọi Worker `hsk5-gemini-feedback`.

## Xuất bản bằng GitHub Pages

1. Đẩy thư mục này lên một repo GitHub (nhánh `main`).
2. Vào repo → **Settings → Pages** → Source: **Deploy from a branch**, Branch: `main`, thư mục `/ (root)` → Save.
3. Sau 1–2 phút, trang chạy tại `https://<tên-github>.github.io/<tên-repo>/`.
   - Bài 2: `https://<tên-github>.github.io/<tên-repo>/bai-2/`
   - Bài 3: `https://<tên-github>.github.io/<tên-repo>/bai-3/`
   - Bài 4: `https://<tên-github>.github.io/<tên-repo>/bai-4/`

## Nhúng vào Google Sites

1. Mở Google Site → trang muốn đặt bài → **Chèn (Insert) → Nhúng (Embed) → Theo URL (By URL)**.
2. Dán URL GitHub Pages của bài (ví dụ `.../bai-3/`) → Chèn. Kéo khung nhúng cho đủ rộng và cao (chiều cao khoảng 900–1200px để học sinh cuộn thoải mái).
3. Nếu muốn nhúng bằng mã: **Chèn → Nhúng → Nhúng mã (Embed code)**, dán:

```html
<iframe src="https://<tên-github>.github.io/<tên-repo>/bai-3/" width="100%" height="1100" style="border:0" loading="lazy" allow="autoplay"></iframe>
```

Lưu ý: học sinh làm bài ngay trong khung nhúng; bài làm lưu trên trình duyệt của từng máy. Âm thanh phát trực tiếp từ GitHub Pages.

## Cập nhật bài mới

Thêm thư mục `bai-5/` (gồm `index.html` + `audio/`), thêm một thẻ liên kết trong `index.html` trang chủ, rồi đẩy lên GitHub — GitHub Pages tự cập nhật sau 1–2 phút.
