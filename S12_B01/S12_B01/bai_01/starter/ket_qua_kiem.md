# Phiếu kết quả đo trang cũ

Họ tên: Phạm Gia Bảo
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): chrome

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | `innerWidth` = 980 (`scrollWidth` = 980 px). Trang dựng ở 980 px rồi thu nhỏ còn 0,4 lần nên chữ 14 px của menu hiện còn khoảng 5,6 px; không thấy cuộn ngang nhưng không đọc được. |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | `scrollWidth` = 512 px (`innerWidth` = 512). Khung lọc 240 px (`.filter-panel`) và thẻ sản phẩm 200 px (`.product-card`) không co nên phần bố cục chính vượt mép phải 390 px. |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Nút "Thêm vào giỏ" (`.add-link`) cao 25 px; liên kết menu (`.main-nav a`) là chữ 14 px nội tuyến bị bẻ hai dòng. |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | `innerWidth` = 390, `scrollWidth` = 390 px. Mọi thứ xếp dọc một cột, không phần tử nào vượt mép phải. |
