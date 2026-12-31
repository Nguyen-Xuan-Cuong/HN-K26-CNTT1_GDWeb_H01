# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 11
- **Họ tên:** Nguyễn Xuân Cường
- **Lớp:** CNTT1
- **Link repository:** https://github.com/Nguyen-Xuan-Cuong/HN-K26-CNTT1_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://claude.ai/share/fa9e9772-280e-44d5-abda-32031ff58631

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file maytra/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 2 / 3 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` (dòng 2-4) | Mọi bề rộng: ảnh bị cố định cao 300px nên méo, sai tỉ lệ; rõ nhất ở 390px, ảnh thẻ hẹp mà cao | `img { max-width: 100%; height: auto; }` |
| 2 | `@media (min-width: 1024px)` đặt trước `@media (min-width: 768px)` (dòng 12) | Từ 1024px: cả hai cùng đúng, quy tắc 768px viết sau ghi đè nên vẫn chỉ 3 thẻ mỗi hàng | Viết media query từ nhỏ đến lớn: 768px trước, 1024px sau |
| 3 | `.card { flex-basis: 25%; }` (dòng 14) | Từ 1024px (kể cả khi đã đổi đúng thứ tự): 4 × 25% cộng 3 khoảng `gap` 1rem vượt 100%, thẻ thứ 4 xuống dòng | Dùng `flex-basis: 23%` để chừa chỗ cho `gap` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 2 | 165 | Không |
| 768px | 3 | 219 | Không |
| 1280px | 4 | 271 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số đo khớp yêu cầu ở Mục 4.7: 2 / 3 / 4 thẻ mỗi hàng và không có cuộn ngang ở cả ba bề rộng.
