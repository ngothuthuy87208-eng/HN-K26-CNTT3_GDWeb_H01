# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:**Ngô THu Thúy
- **Lớp:**CNTT3
- **Link repository:**https://github.com/ngothuthuy87208-eng/HN-K26-CNTT3_GDWeb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/HbHmLyDOsNuO

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Ô thống kê xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Mọi bề rộng (đặc biệt `390px` và `1280px`): ảnh bị khóa cứng chiều cao `300px` nên méo, kéo giãn hoặc cắt tỉ lệ. | Đổi thành `max-width: 100%; height: auto;` |
| 2 | `@media (min-width: 1024px)` đặt trước `@media (min-width: 768px)` | Từ `1024px` trở lên (`1280px`): quy tắc `768px` đứng sau ghi đè `flex-basis: 23%` bằng `48%`, khiến hàng thẻ chỉ còn 2 thẻ thay vì 4 thẻ. | Đưa `@media (min-width: 768px)` lên trước, `@media (min-width: 1024px)` xuống sau. |
| 3 | `@media (min-width: 768)` | Từ `768px` trở lên (`768px`, `1280px`): thiếu đơn vị `px` nên trình duyệt bỏ qua toàn bộ block -> header và `.stats` vẫn xếp dọc, `.card` không lên 2 cột. | Sửa thành `@media (min-width: 768px)` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | <điền px thực tế> | Không |
| 768px | 2 | <điền px thực tế> | Không |
| 1280px | 4 | <điền px thực tế> | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Trước khi bổ sung khối `/* PHA_2 */`, file `style.css` để trống phần responsive và `.card-list` / `.stats` nên chưa đạt 1 / 2 / 4 thẻ mỗi hàng; sau khi áp dụng CSS mới, cần đối chiếu số pixel thực tế trên DevTools.