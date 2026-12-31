# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 05
- **Họ tên: Hoàng Khánh Nhi**
- **Lớp:CNTT02**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini): Claude**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file codenhi/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 2 thẻ mỗi hàng
- [x] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 3–4: img đặt width: 100%; height: 300px;| Mọi bề rộng: ảnh luôn cao 300px và bị kéo theo bề ngang khung, nên méo (bè ra hoặc bóp lại). Ảnh nhỏ như logo, icon cũng bị phóng to.| Thay bằng max-width: 100%; height: auto;|
| 2 | Dòng 8 và 23: flex-direction của .layout bị đảo ngược| Dưới 1024px: sidebar nằm cạnh nội dung, hai cột bị ép hẹp, có thể cuộn ngang trên điện thoại. Từ 1024px: sidebar rơi xuống dưới, chỉ rộng 280px.| Dòng 8 đổi thành column, dòng 23 đổi thành row|
| 3 | Dòng 15: @media (min-width: 768) thiếu đơn vị px| Trình duyệt coi điều kiện không hợp lệ và bỏ qua cả khối. Từ 768 đến 1023px: thẻ phim không chuyển thành 2 thẻ/hàng.| @media (min-width: 768px)|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ phim trên hàng đầu | Chiều rộng thẻ phim đầu tiên (px) | Sidebar nằm bên phải hay bên dưới | Trang có cuộn ngang không |
| ------- | ------------------------- | --------------------------------- | --------------------------------- | ------------------------- |
| 390px   | 1 | 351 | Bên dưới | Không |
| 768px   | 2 | 331.77 | Bên dưới | Không |
| 1280px  | 3 | 246 | Bên phải | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Cả ba bề rộng đều khớp yêu cầu Mục 4.7: 1 / 2 / 3 thẻ mỗi hàng, sidebar chỉ nằm bên phải từ 1024px, trang không cuộn ngang.
