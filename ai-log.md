# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `2. Bối cảnh & Vấn đề: Dự án ex08/app: đọc docs/incident.md. npm test vẫn xanh. 3. Quy tắc nghiệp vụ: Trong cùng phòng, cùng ngày, hai lịch đã đặt không được chồng giờ, kể cả lịch lặp. Lịch lặp bị trùng một số tuần thì web phải hỏi trước khi đặt các tuần còn lại. Không tự xóa lịch của người dùng. 4. Yêu cầu bài toán: Tái hiện đúng hai bước trong lời kể trên web, rồi chạy node scripts/find-overlaps.js. Thử đổi thứ tự (đặt lịch lặp trước, lịch lẻ sau) và ghi kết quả, để thu hẹp chỗ nghi. Giao agent: test trượt, nguyên nhân, rồi mới sửa. Hai commit. Chạy lại find-overlaps.js, viết vài dòng cho lễ tân: bản sửa có làm mất cặp trùng đã có không, nên xử lý thế nào.` | Tái hiện sự cố qua API `/api/bookings` trên `http://localhost:5190`, chạy `node scripts/find-overlaps.js` (1 cặp trùng), thử đổi thứ tự (trả về 409), chỉ ra lỗi ở `server/index.js` dòng 156 (`date` thay vì `candidateDate`), tạo 2 commit (`fdce92d` cho test trượt và `0332bb4` cho bản sửa), chạy `npm test` (28/28 pass), chạy lại `find-overlaps.js` và viết lời nhắn cho lễ tân. | Kiểm tra `git log --oneline -n 3`, chạy `npm test`, chạy `node scripts/find-overlaps.js`, đọc diff ở `server/index.js` và `tests/booking.api.test.js`. |
| 2 | `Mã, tài liệu và các bảng mà mục 4 yêu cầu. Bảng chưa có tệp riêng thì ghi vào answers.md. ai-log.md: chép từ templates/ai-log.md trong gói rồi điền. Thư mục evidence/: ảnh hoặc đoạn chép kết quả chạy lệnh. Làm các yêu cầu trên giúp tôi` | Tạo `answers.md`, `ai-log.md` (theo `templates/ai-log.md`) và các tệp kết quả chạy lệnh trong `evidence/`. | Đọc lại nội dung `answers.md`, `ai-log.md` và đối chiếu số liệu trong `evidence/` với kết quả chạy thực tế. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Khi tái hiện trên web qua `browser` subagent, Chrome không bật remote debugging (`DevToolsActivePort` không tồn tại) nên agent không thao tác trực tiếp trên giao diện trình duyệt mà gửi trực tiếp HTTP POST tới `http://localhost:5190/api/bookings` (cùng payload với `BookingForm.jsx`).
- Phát hiện bằng cách nào: Đọc thông báo lỗi `chrome_devtools` và phần lưu ý trong câu trả lời của agent.
- Đã xử lý và kiểm lại ra sao: Ghi rõ điều kiện này vào `answers.md`, `ai-log.md` và `evidence/reproduce-and-overlaps.txt`; kiểm tra lại dữ liệu trong `server/data.db` bằng `node scripts/find-overlaps.js` xác nhận đã tái hiện đúng cặp trùng ngày `2027-03-29` (`09:00-10:00`) ở Phòng Sen (`roomId: 1`).
