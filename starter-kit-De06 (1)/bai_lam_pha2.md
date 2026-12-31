# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 06
- **Họ tên:** Hoàng Hải Yến
- **Lớp:** CNTT2
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file doithong/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 1 thẻ mỗi hàng
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `@media (min-width: 768)` | Media query không hợp lệ nên bị bỏ qua ở mọi bề rộng (từ `768px` trở lên không áp dụng quy tắc trong khối) | Đổi thành `@media (min-width: 768px)` |
| 2 | `.card { flex-direction: row; }` và trong `@media` đặt `flex-direction: column;` | Ngược yêu cầu Mục 4.7: ở màn nhỏ/dưới `768px` thẻ nằm ngang, từ `768px` trở lên lại xếp dọc (nếu media query được áp dụng) | Đổi quy tắc gốc thành `flex-direction: column;` và trong `@media (min-width: 768px)` đặt `flex-direction: row;` |
| 3 | `img { width: 100%; height: 300px; }` | Phá tỉ lệ ảnh ở mọi bề rộng (ảnh bị kéo dãn/bóp méo hoặc cắt khung, không theo `max-width: 100%; height: auto;`) | Đổi thành `max-width: 100%; height: auto;` (hoặc giữ `width: 100%; height: auto;` nếu cần full chiều ngang khung) |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 343,19| không|
| 768px | 1 |675,83 | không|
| 1280px | 1 |1109 |không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân: