# Decisions

One line per change to copy or behavior against the landing page merged in PR #4. Newest last.

- 2026-12-08: thay nhãn 'Coming soon to the App Store' bằng badge chính thức 'Download on the App Store' link tới apps.apple.com/app/id6841538641, vì app 1.0 đã live.
- 2026-12-08: bỏ style nút "Coming soon" (`cursor:not-allowed`, nền xám); nút App Store giờ là badge Apple đen, cao 52px, giữ nguyên artwork, hover nhấc nhẹ 2px.
- 2026-12-08: thêm favicon (`favicon.ico` 16+32, `favicon-32.png`, `apple-touch-icon.png`) lấy từ icon app đã ship, gắn vào cả 4 trang.
- 2026-12-08: thêm `apple-itunes-app` (app-id=6841538641) trên trang chủ để iOS Safari hiện Smart App Banner.
- 2026-12-08: thêm `og-image.png` (1200×630) và thẻ og/twitter (`summary_large_image`) cho cả 4 trang; trang con có `og:title`/`og:description` theo title và meta description của chính trang. Mục "Coming soon" của tính năng phim sắp chiếu giữ nguyên.
