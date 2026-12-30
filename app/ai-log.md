# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Tái hiện đúng hai bước trong lời kể trên web, rồi chạy node scripts/find-overlaps.js. Thử đổi thứ tự (đặt lịch lặp trước, lịch lẻ sau) và ghi kết quả, để thu hẹp chỗ nghi.` | Trả về kết quả tái hiện (bước 1 `201`, bước 2 `201` tạo đủ 4 tuần không hỏi; `find-overlaps.js` ra 1 cặp trùng `id 4` và `id 6` ngày `2027-03-29`) và kết quả đổi thứ tự (lặp trước `201`, lẻ sau bị chặn `409`). | Kiểm tra trực tiếp đầu ra `POST /api/bookings`, `node scripts/find-overlaps.js` và đối chiếu với `server/index.js` dòng 155. |
| 2 | `Giao agent: test trượt, nguyên nhân, rồi mới sửa. Hai commit. Chạy lại find-overlaps.js, viết vài dòng cho lễ tân: bản sửa có làm mất cặp trùng đã có không, nên xử lý thế nào.` | Viết test mới trong `tests/booking.api.test.js`, chạy `npm test` thấy trượt (`201 !== 409`), commit 1 (`dc80fd8`); nêu nguyên nhân `clashStmt.get` dùng `date` thay vì `candidateDate` ở `server/index.js`, sửa và chạy `npm test` xanh 28/28, commit 2 (`cfb8844`); chạy lại `find-overlaps.js` và viết hướng dẫn cho lễ tân. | Chạy `npm test` (28/28 pass), kiểm tra `git log` đúng 2 commit tách biệt (test trượt trước, sửa sau), và chạy `node scripts/find-overlaps.js` xác nhận cặp trùng cũ vẫn còn nguyên. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Khi thử tái hiện trực tiếp trên trình duyệt qua công cụ `browser` subagent, Chrome trên máy chưa bật remote debugging (`DevToolsActivePort` không tồn tại) nên agent không mở được giao diện web bằng Chrome tự động.
- Phát hiện bằng cách nào: Đọc thông báo lỗi từ `browser` subagent (`Could not find DevToolsActivePort for chrome`).
- Đã xử lý và kiểm lại ra sao: Chạy server và Vite dev server (`localhost:5190`), gọi trực tiếp đúng payload của `BookingForm.jsx` qua `/api/bookings` trên `localhost:5190`, đồng thời bổ sung test tích hợp trong `tests/booking.api.test.js` và lưu đầy đủ log vào `evidence/` để kiểm chứng.
