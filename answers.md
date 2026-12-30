# Kết quả bài toán ex08

## 1. Tái hiện sự cố theo `docs/incident.md` & chạy `find-overlaps.js`

| Bước | Thao tác | Payload gửi `/api/bookings` | Kết quả trả về |
|---|---|---|---|
| 1 (Anh Minh) | Đặt lịch lẻ Phòng Sen ngày `29/03/2027`, `09:00–10:00` | `roomId: "1", date: "2027-03-29", startTime: "09:00", endTime: "10:00"` | `201 { ok: true }` |
| 2 (Chị Hà) | Đặt lịch lặp hằng tuần Phòng Sen từ `22/03/2027` (4 tuần), `09:00–10:00`, `skipConflicts: false` | `roomId: "1", date: "2027-03-22", repeatWeekly: true, weeks: 4, skipConflicts: false` | `201` — Web **không hỏi xác nhận**, tạo đủ 4 buổi (`2027-03-22`, `2027-03-29`, `2027-04-05`, `2027-04-12`) |

Kết quả `node scripts/find-overlaps.js`:
- Phát hiện **1 cặp trùng**: `firstId: 4`, `secondId: 6`, `roomId: 1`, `date: '2027-03-29'`, `firstSlot: '09:00-10:00'`, `secondSlot: '09:00-10:00'`.

---

## 2. Thử đổi thứ tự (đặt lịch lặp trước, lịch lẻ sau)

| Bước | Thao tác | Kết quả trả về | Nhận xét thu hẹp chỗ nghi |
|---|---|---|---|
| 1 | Đặt lịch lặp hằng tuần Phòng Trúc (`roomId: "2"`) từ `03/05/2027` (4 tuần), `09:00–10:00` | `201`, tạo đủ 4 buổi (`2027-05-03`, `2027-05-10`, `2027-05-17`, `2027-05-24`) | Lịch lặp tạo thành công |
| 2 | Đặt lịch lẻ Phòng Trúc ngày `10/05/2027`, `09:00–10:00` | `409 { error: 'Phòng đã có người đặt trong giờ này' }` | Luồng đặt lịch lẻ kiểm tra trùng đúng; lỗi nằm ở nhánh kiểm tra trùng của **lịch lặp hằng tuần** cho các tuần sau ngày bắt đầu |

---

## 3. Test trượt → Nguyên nhân → Sửa lỗi (2 commit)

| Hạng mục | Chi tiết |
|---|---|
| **Test trượt (Commit 1: `fdce92d`)** | Thêm test `detects conflicts on later weeks of a weekly recurring booking and skips them only when confirmed` trong `tests/booking.api.test.js`. Chạy `npm test` trượt ở assertion `201 !== 409` (27/28 pass, 1 fail). |
| **Nguyên nhân gốc** | Ở `server/index.js` (dòng 156), vòng lặp kiểm tra từng `candidateDate` nhưng lại truyền `date` (ngày bắt đầu) vào `clashStmt.get(roomId, date, endTime, startTime)`. Do tuần đầu (`2027-03-22`) trống nên mọi tuần sau đều bị coi là không trùng. |
| **Bản sửa (Commit 2: `0332bb4`)** | Sửa `server/index.js` (dòng 156) thành `clashStmt.get(roomId, candidateDate, endTime, startTime)`. Chạy lại `npm test`: **28/28 pass** (3 suites, 0 fail). |

---

## 4. Chạy lại `find-overlaps.js` & Lời nhắn cho lễ tân

- Chạy lại `node scripts/find-overlaps.js` sau khi sửa: vẫn ghi nhận **1 cặp trùng** (`firstId: 4`, `secondId: 6`, `roomId: 1`, `date: '2027-03-29'`, `09:00-10:00`).

**Lời nhắn cho lễ tân:**
> Bản sửa chỉ ngăn phát sinh thêm lịch lặp bị trùng kể từ sau khi cập nhật và **không tự động xóa hay hủy** các cặp lịch đã trùng sẵn trong cơ sở dữ liệu (cặp trùng ngày `29/03/2027` lúc `09:00–10:00` ở Phòng Sen vẫn còn).
> Để xử lý, lễ tân vui lòng liên hệ hai nhóm (anh Minh và chị Hà) để thống nhất giữ lại một lịch và chuyển phòng hoặc đổi giờ cho nhóm còn lại, sau đó người đặt vào mục **Lịch của tôi** bấm **Hủy lịch** (hoặc đổi giờ) đối với buổi bị trùng.
