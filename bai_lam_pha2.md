# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:** Cao Trần Tuấn Kiệt
- **Lớp:** CNTT1
- **Link repository:** https://github.com/caotrantuankiet0106-ux/b-i-hakathon
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** Chưa có link Share

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | 4 (`height: 300px`) | Ở 390px, ảnh bị ép cao 300px dù banner chỉ rộng khoảng 351px và ảnh bánh rộng khoảng 318px; ảnh bị méo, sai tỉ lệ. | Bỏ chiều cao cố định; dùng `height: auto`, `max-width: 100%`, và đặt `aspect-ratio` phù hợp cho banner/ảnh thẻ. |
| 2 | 18 (`min-width: 768`) | Media query thiếu đơn vị nên không hợp lệ; ở 768px/1280px header vẫn giữ bố cục dọc và thẻ không nhận cấu hình 2 cột. | Sửa thành `@media (min-width: 768px)`. |
| 3 | 12 (`min-width: 1024px`) | Quy tắc 3 cột chỉ bắt đầu từ 1024px, trong khi thiết kế yêu cầu 3 cột ở 1280px và 2 cột ở 768px; kết hợp query lỗi ở dòng 18 khiến màn 768px còn 1 cột. | Dùng media query hợp lệ từ 768px cho 2 cột và breakpoint màn rộng (ví dụ 1024px) cho 3 cột. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 350 | Không (theo CSS/thiết kế) |
| 768px | 2 | 331.78 | Không (theo CSS/thiết kế) |
| 1280px | 3 | 357.12 | Không (theo CSS/thiết kế) |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Các số đo trên là giá trị dự kiến theo CSS và ảnh thiết kế: ở 390px, 768px và 1280px lần lượt có 1, 2 và 3 thẻ ở hàng đầu. Cần xác nhận lại bằng DevTools trên trình duyệt trước khi nộp số đo thực tế.
