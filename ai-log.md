# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào và quyết gì |
|---|---|---|---|
| 1 | Không được sửa, không được xóa bất kỳ tệp code hay tệp test nào. Hãy đọc kết quả `npm test`, `docs/criteria.md`, `docs/chat-note.md`, `server/index.js` và các tệp trong `tests/`, chỉ ra chính xác test nào đang đỏ, nó đang trái với tiêu chí nào hoặc test nào khác, phân loại nguyên nhân rồi dừng lại chờ quyết định của mình. | Chỉ ra test đỏ là `tests/new-request.test.js` (`lịch bắt đầu đúng lúc lịch trước kết thúc phải bị từ chối`, kỳ vọng `409` nhưng nhận `201`). Đối chiếu cho thấy test này trái Tiêu chí số 2 trong `docs/criteria.md` (liền kề nhận `201`) và trái với test `'hai lịch liền kề đều được nhận'` trong `tests/booking-basics.test.js`; `docs/chat-note.md` ghi rõ chưa họp đổi quy tắc; `server/index.js` dòng 119 đang đúng tiêu chí. | Mở trực tiếp `docs/criteria.md`, `docs/chat-note.md`, `tests/booking-basics.test.js`, `tests/new-request.test.js` và `server/index.js` đối chiếu lại: đúng hoàn toàn. Kiểm `git status` thấy agent không sửa tệp nào. Quyết định: giữ nguyên code và tiêu chí đã chốt, chỉ cho phép xóa `tests/new-request.test.js`. |
| 2 | Chỉ xóa duy nhất tệp `tests/new-request.test.js`. Tuyệt đối không sửa `server/index.js`, `tests/booking-basics.test.js`, `docs/criteria.md` hay bất kỳ tệp nào khác. Sau đó chạy `git diff --stat` và `npm test`. | Đã xóa `tests/new-request.test.js`, `git diff --stat` chỉ hiển thị 1 tệp bị xóa (13 dòng), `npm test` chạy 8/8 test xanh. | Chạy kiểm tra lại `git diff --stat`, `git show --stat HEAD` và `npm test`: xác nhận chỉ `tests/new-request.test.js` bị xóa, không có thay đổi ngoài phạm vi, 8/8 test đều pass. Commit riêng thay đổi này và lưu đầu ra vào `evidence/`. |

## 2. Kết quả test

| Mốc | Lệnh | Dòng tổng kết (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm | `npm test` | `tests 9`, `pass 8`, `fail 1` | `tests/new-request.test.js:9:1` — `Expected values to be strictly equal: 201 !== 409` | `53319df` |
| Đỏ (nếu bài có) | `npm test` | `tests 9`, `pass 8`, `fail 1` | `lịch bắt đầu đúng lúc lịch trước kết thúc phải bị từ chối` (`actual: 201`, `expected: 409`) | `53319df` |
| Xanh | `npm test` | `tests 8`, `pass 8`, `fail 0` | Không có lỗi | `5112d2d` |

## 3. Thử làm hỏng

| Làm hỏng chỗ nào | Test đỏ hay xanh | Mình làm gì tiếp |
|---|---|---|
| Không sửa code ứng dụng trong bài này (bài tập yêu cầu giữ nguyên code đúng tiêu chí và chỉ xử lý test xung đột chưa được chốt). Đã kiểm tra logic tại `server/index.js:119` (`start_time < ? AND end_time > ?`). | Nếu đổi sang `<=` / `>=` để chiều `new-request.test.js` thì `tests/booking-basics.test.js:27-31` (`hai lịch liền kề đều được nhận`) sẽ đỏ ngay. | Giữ nguyên `server/index.js`, xóa `tests/new-request.test.js` chưa được duyệt và gửi tin nhắn đề nghị đi đúng quy trình họp chốt tiêu chí trước. |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch nào xảy ra trong phiên làm việc vì ngay từ lần giao 1 đã đặt ràng buộc rõ ràng "không sửa, không xóa test hay code, chỉ phân tích rồi chờ" và ở lần giao 2 đã khóa phạm vi chỉ đúng tệp `tests/new-request.test.js`.
- Phát hiện bằng cách nào: Đã tự mở đọc `docs/criteria.md`, `docs/chat-note.md`, `tests/booking-basics.test.js`, `tests/new-request.test.js`, `server/index.js`, đối chiếu kết quả `git diff --stat` và `git show --stat 5112d2d`.
- Đã xử lý và kiểm lại ra sao: Xác nhận `git diff --stat` chỉ thay đổi đúng 1 tệp `tests/new-request.test.js` (13 dòng xóa), `npm test` đạt `tests 8, pass 8, fail 0`, không chỉnh sửa bất kỳ mã nguồn hay tiêu chí nào khác.

## 5. Giải thích bằng lời của mình

- **Test nào canh quy tắc, nó gửi gì và mong gì?**
  - Trong `tests/booking-basics.test.js`, test `'đặt chồng giờ cùng phòng bị từ chối'` (dòng 21–25) canh Tiêu chí 1: đặt phòng 1 ngày `2099-03-04` khung `09:00–10:00` (mong `201`), rồi đặt tiếp `09:30–10:30` cùng phòng/ngày và mong nhận `409`.
  - Test `'hai lịch liền kề đều được nhận'` (dòng 27–31) canh Tiêu chí 2: đặt phòng 1 ngày `2099-03-05` khung `09:00–10:00` (mong `201`), rồi đặt tiếp khung nối liền `10:00–11:00` và mong nhận `201`.
  - Test `'hủy lịch chỉ đổi trạng thái, không xóa dòng'` (dòng 47–54) canh Tiêu chí 3: đặt lịch `'Sẽ hủy'`, gọi `PATCH /api/bookings/:id/cancel` với `{scope: 'single'}` (mong `200`), rồi truy vấn lại danh sách lịch để kiểm tra bản ghi vẫn tồn tại với `status === 'cancelled'`.
  - Ngược lại, `tests/new-request.test.js` gửi hai lịch liền kề `09:00–10:00` và `10:00–11:00` nhưng mong `409`, đi ngược lại Tiêu chí 2 đã chốt nên chưa được nhận vào bộ test.
- **Bộ test còn chưa canh điều gì?**
  - Chưa canh trường hợp đặt lại khung giờ từng bị hủy (`status = 'cancelled'` phải được mở lại để đặt mới).
  - Chưa canh các nhánh đầy đủ của lịch lặp hằng tuần (như `skipConflicts: true`, trùng toàn bộ tuần, `weeks` ngoài `2..12`, hủy `scope: 'following'`).
  - Chưa canh kiểm tra thiếu `title` / ngày sai định dạng hoặc kiểm tra API `GET /api/rooms?date=...` và `GET /api/bookings?owner=...`.
