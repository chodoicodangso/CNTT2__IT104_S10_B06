# Nhật ký giữ - sửa - loại bỏ: trang Tất Sọc Vui

Họ tên: Trịnh Nguyễn Vương Lâm
Lớp: CNTT2

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `.product-grid`, `.product-card` (`css/style.css`, dòng 82-94) | Giữ | Đúng Flexbox, xuống dòng, `gap: 24px`, `flex: 1 1 220px` | 1280 px: 4 thẻ/hàng; 768 px: 2 thẻ/hàng; 390 px: 1 thẻ/hàng; cách nhau 24 px |
| `body`, `.product-price`, `.cart-link` (`css/style.css`, dòng 6-13, 70-77, 105-109) | Giữ | Đúng bảng màu và phông Nunito | `kiem_tra.py` đạt màu HEX, phông web; Computed: `#fafafa`, `#22252e`, `#b5401e`, `#f3a712` |
| `.site-header` (`css/style.css`, dòng 22-35) | Sửa | Thiếu căn giữa dọc; thêm `align-items: center;` và `height: auto;` cho `.logo` | 1280 px: `.logo`, `.main-nav`, `.shop-tools` cùng tâm dọc `40,8 px` |
| `.search-form input` (`css/style.css`, dòng 65) | Sửa | `360px` tràn ngang ở 390 px; đổi thành `220px` + `flex-wrap: wrap;` ở `.search-form` | 390 px: `html` rộng 375 px, `maxRight = 375 px`, không tràn ngang |
| `<table class="footer-table">` (`index.html`, dòng 60-81) | Sửa | Bảng dùng để dàn trang; đổi sang `.footer-columns` và 4 `.footer-col` | `kiem_tra.py` trước sửa báo lỗi bảng chứa `h2`, thiếu `th`; sau sửa đạt 34/34 |
| `.footer-table` (`css/style.css`, dòng 127-136) | Loại bỏ | Xóa CSS bảng cũ, thay bằng `.footer-columns` và `.footer-col` Flexbox | 1280 px: 4 cột/hàng; 768 px: 3+1 cột; 390 px: 1 cột/hàng |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Computed, đo vị trí, chế độ thiết bị) | So với yêu cầu ở 390, 768, 1280 px |
|---|---|---|---|---|
| Chân trang dùng `<table>` (`index.html`, 60-81; `css/style.css`, 127-136) | Thấy | Không thấy | Thấy (390 px không xuống dòng) | Thấy |
| `.site-header` thiếu `align-items: center` (`css/style.css`, 22-30) | Không thấy | Không thấy | Thấy | Thấy |
| `.search-form input` `360px` tràn ở 390 px (`css/style.css`, 65) | Không thấy | Không thấy | Thấy (390 px tràn ngang) | Thấy |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: Cách sửa tràn ngang 390 px, căn giữa dọc header và đổi footer sang Flexbox.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Giữ `align-items: center;`, `width: 220px;`, `.footer-columns`/`.footer-col`; kiểm chứng bằng `kiem_tra.py` (34/34) và đo ở 390, 768, 1280 px.
- Đề xuất tôi loại, và vì sao: Loại `max-width: 100%;` vì `kiem_tra.py` báo chưa học thuộc tính này.
