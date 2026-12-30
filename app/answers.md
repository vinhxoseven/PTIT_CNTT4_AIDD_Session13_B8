# Báo cáo xử lý lỗi trùng lịch phòng họp (ex08)

## 1. Tái hiện lỗi theo lời kể & chạy `find-overlaps.js`

Theo `docs/incident.md`:
1. **Bước 1 (Anh Minh):** Đặt lịch lẻ tại **Phòng Sen** (`roomId = 1`), ngày `29/03/2027` (`2027-03-29`), khung giờ `09:00–10:00` (`repeatWeekly = false`).
   - Kết quả: `201 Created` (`{"ok":true}`).
2. **Bước 2 (Chị Hà):** Đặt lịch lặp hằng tuần tại **Phòng Sen** (`roomId = 1`), bắt đầu từ ngày `22/03/2027` (`2027-03-22`), số tuần `4`, khung giờ `09:00–10:00` (`repeatWeekly = true`, `skipConflicts = false`).
   - Kết quả: `201 Created` (`{"ok":true,"createdCount":4,...,"dates":["2027-03-22","2027-03-29","2027-04-05","2027-04-12"]}`). Hệ thống **không** trả về `409` (`partialConflict: true`) và **không** hỏi xác nhận trước khi đặt.
3. **Chạy `node scripts/find-overlaps.js`:**
   - Phát hiện **1 cặp trùng**: `firstId = 4`, `secondId = 6`, `roomId = 1`, `date = '2027-03-29'`, `firstSlot = '09:00-10:00'`, `secondSlot = '09:00-10:00'`.

*(Xem chi tiết đầu ra lệnh tại `evidence/01-reproduce-and-find-overlaps.txt`.)*

---

## 2. Thử đổi thứ tự (đặt lịch lặp trước, lịch lẻ sau) để thu hẹp chỗ nghi

Thử nghiệm trên **Phòng Trúc** (`roomId = 2`), khung giờ `09:00–10:00`:

| Thứ tự thử | Bước 1 | Bước 2 | Kết quả quan sát | Kết luận thu hẹp |
|---|---|---|---|---|
| **Theo lời kể** (lẻ trước, lặp sau) | Đặt lịch lẻ ngày `29/03/2027` (`201`) | Đặt lịch lặp 4 tuần từ `22/03/2027` (`201`) | Lịch lặp đặt luôn cả ngày `29/03/2027`, không hỏi | Lỗi xảy ra khi kiểm tra trùng trong luồng **đặt lịch lặp** |
| **Đổi thứ tự** (lặp trước, lẻ sau) | Đặt lịch lặp 4 tuần từ `03/05/2027` (`201`, tạo 4 buổi gồm `10/05/2027`) | Đặt lịch lẻ ngày `10/05/2027` | Trả về `409 Conflict`: `{"error":"Phòng đã có người đặt trong giờ này"}` | Luồng đặt lịch lẻ kiểm tra trùng đúng; lịch lặp đã lưu đủ các tuần vào DB |

**Thu hẹp chỗ nghi:**
- Luồng đặt lịch lẻ (`!repeatWeekly`) kiểm tra trùng chính xác.
- Luồng tạo lịch lặp (`repeatWeekly = true`) lưu đủ các ngày vào bảng `bookings`.
- Lỗi nằm riêng ở bước **kiểm tra trùng từng tuần khi đặt lịch lặp**: chỉ kiểm tra ngày đầu tiên (`22/03/2027`), bỏ sót các tuần kế tiếp (`29/03/2027`, ...).

*(Xem chi tiết đầu ra lệnh tại `evidence/02-reverse-order-test.txt`.)*

---

## 3. Nguyên nhân gốc rễ & sửa lỗi (2 commit)

- **Nguyên nhân:** Trong `server/index.js` (hàm xử lý `POST /api/bookings` khi `repeatWeekly === true`), vòng lặp duyệt từng `candidateDate` trong `candidateDates` nhưng lại truyền biến `date` (ngày bắt đầu chuỗi lặp) vào `clashStmt.get(...)` thay vì `candidateDate`:
  ```js
  for (const candidateDate of candidateDates) {
    if (clashStmt.get(roomId, date, endTime, startTime)) { // Lỗi: dùng `date` thay vì `candidateDate`
  ```
  Do đó, nếu tuần đầu tiên (`date`) còn trống thì mọi tuần sau đều bị coi là không trùng dù đã có lịch đặt.

- **Quy trình 2 commit:**
  1. **Commit 1 (`dc80fd8`):** `test: add failing test for recurring booking conflict on subsequent weeks` — Thêm test trong `tests/booking.api.test.js` kiểm tra đặt lịch lẻ tuần thứ 2 rồi đặt lịch lặp từ tuần thứ 1 (`skipConflicts: false` phải trả về `409` với `partialConflict: true`, `conflictDates: ['2031-02-10']`, `availableDates: ['2031-02-03', '2031-02-17', '2031-02-24']`; sau đó `skipConflicts: true` mới tạo 3 buổi còn trống). Chạy `npm test` thấy test mới trượt (`201 !== 409`).
  2. **Commit 2 (`cfb8844`):** `fix: check conflict against candidateDate in recurring bookings` — Sửa `date` thành `candidateDate` trong `clashStmt.get(roomId, candidateDate, endTime, startTime)` ở `server/index.js`. Chạy lại `npm test`: toàn bộ 28/28 test đạt (`pass 28, fail 0`).

---

## 4. Chạy lại `find-overlaps.js` & lời nhắn cho lễ tân

- **Kết quả chạy lại `node scripts/find-overlaps.js` sau khi sửa:**
  Vẫn còn **1 cặp trùng** (`firstId: 4`, `secondId: 6`, `roomId: 1`, `date: '2027-03-29'`, `09:00-10:00`).

- **Gửi lễ tân:**
  - **Bản sửa có làm mất cặp trùng đã có không?** **Không.** Bản sửa chỉ chặn và hỏi xác nhận với các lịch đặt mới từ nay về sau, **không tự ý xóa** bất kỳ lịch nào người dùng đã đặt trước đó (đúng quy tắc không tự xóa lịch của người dùng).
  - **Nên xử lý cặp trùng ngày 29/03/2027 thế nào?** Lễ tân vui lòng liên hệ hai nhóm (anh Minh và chị Hà) để thống nhất phương án: một nhóm chuyển sang phòng khác còn trống (ví dụ Phòng Trúc hoặc Phòng Mai) hoặc dời sang khung giờ khác trong ngày `29/03/2027`. Sau khi hai bên đồng ý, vào mục **Lịch của tôi** trên web, bấm **Hủy lịch** ở lịch được nhường (hoặc dùng lịch mới đã đặt) để giải phóng khung giờ trùng; các tuần lặp còn lại của chị Hà vẫn giữ nguyên bình thường.
