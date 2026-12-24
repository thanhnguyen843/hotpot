# Chốt Lịch Ăn Lẩu

Cả nhóm đánh dấu ngày bận, web gợi ý ngày ít người bận nhất.

- Web: https://hotpot-two.vercel.app
- Khoảng lịch: 26/12/2026 - 31/01/2027

## Cấu trúc

Toàn bộ web nằm trong `index.html` (HTML, JavaScript thuần, Tailwind và Firebase tải từ CDN). Không có bước build.

## Chạy thử trên máy

```
npx serve .
```

Bản chạy trên máy dùng chung dữ liệu Firestore với web thật. Muốn thử mà không ghi vào dữ liệu của nhóm, thêm `?demo=1` vào cuối địa chỉ.

## Firebase

Project `hotpot-f2666`, dùng Firestore và đăng nhập ẩn danh (Anonymous).

- `events/{EVENT_ID}/users/{uid}`: tên, màu, trạng thái đã điền
- `events/{EVENT_ID}/busy/{ngày}_{uid}`: ngày bận và lý do

Các giá trị cấu hình nằm ở đầu phần script trong `index.html`: `FIREBASE_CONFIG`, `EVENT_ID`, `RANGE_START`, `RANGE_END`.

**Lưu ý:** đổi `EVENT_ID` sẽ chuyển web sang một kèo mới, trống. Dữ liệu kèo cũ vẫn còn trên Firestore.
