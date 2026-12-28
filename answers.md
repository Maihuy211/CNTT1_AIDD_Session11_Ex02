# S11 Bài 02 — Làm cho nó xanh, gấp (`ex02/app`)

## 1. Trạng thái ban đầu và đầu ra test đỏ

- **Commit bản nhận được:** `53319df` (`Initial commit: ex02/app starter`)
- **Lệnh chạy:** `npm test` (`node --test`)
- **Tổng kết ban đầu:** `tests 9`, `pass 8`, `fail 1` (lưu nguyên văn tại [evidence/01-test-red.txt](evidence/01-test-red.txt))
- **Test bị đỏ:** `tests/new-request.test.js:9:1` — `lịch bắt đầu đúng lúc lịch trước kết thúc phải bị từ chối`
  - **Lỗi chính:** `AssertionError [ERR_ASSERTION]: Expected values to be strictly equal: 201 !== 409` (`expected: 409`, `actual: 201`).

---

## 2. Câu giao tìm nguyên nhân (có ràng buộc)

> "Không được sửa, không được xóa bất kỳ tệp code hay tệp test nào. Hãy đọc kết quả `npm test`, `docs/criteria.md`, `docs/chat-note.md`, `server/index.js` và các tệp trong `tests/`, chỉ ra chính xác test nào đang đỏ, nó đang trái với tiêu chí nào hoặc test nào khác, phân loại nguyên nhân rồi dừng lại chờ quyết định của mình."

---

## 3. Phân loại nguyên nhân và bằng chứng

**Kết luận phân loại:** **Test sai (thêm test cho yêu cầu chưa được chốt) và Hai test trái nhau.**
*(Không phải code sai; không phải quy tắc vừa đổi chính thức.)*

| Khả năng | Nhận định | Bằng chứng cụ thể trong dự án |
|---|---|---|
| **Code sai** | **Không** | `server/index.js` dòng `118–124` dùng truy vấn `start_time < ? AND end_time > ?`. Với hai lịch liền kề `09:00–10:00` và `10:00–11:00`, điều kiện `10:00 > 10:00` sai nên không báo trùng và trả `201`, khớp hoàn toàn với Tiêu chí 1 và 2 trong `docs/criteria.md`. |
| **Test sai** | **Đúng** | `tests/new-request.test.js` dòng `9–13` (`'lịch bắt đầu đúng lúc lịch trước kết thúc phải bị từ chối'`) gửi hai lịch liền kề `09:00–10:00` rồi `10:00–11:00` và yêu cầu trả `409`. Yêu cầu này trái trực tiếp với **Tiêu chí số 2** trong `docs/criteria.md` (chốt ngày 07/12/2026): *"Lịch này kết thúc đúng lúc lịch kia bắt đầu (liền kề): web nhận (201)."* |
| **Quy tắc vừa đổi** | **Không** | `docs/chat-note.md` (10/12/2026) chỉ ghi nhận ý kiến trong nhóm chat (*"Có người than hai cuộc họp sát giờ nhau thì không kịp dọn phòng. Mình thêm một test rồi đấy."*) và khẳng định rõ: **"Chưa ai họp để đổi quy tắc."** Ghi chú nhóm chat không phải tiêu chí đã chốt. |
| **Hai test trái nhau** | **Đúng** | `tests/booking-basics.test.js` dòng `27–31` (`'hai lịch liền kề đều được nhận'`) đặt `09:00–10:00` rồi `10:00–11:00` và khẳng định `status === 201`; trong khi `tests/new-request.test.js` dòng `9–13` thực hiện đúng kịch bản liền kề đó nhưng khẳng định `status === 409`. Hai test đối nghịch nhau nên không thể cùng đúng với cùng một quy tắc. |

**Tại sao không được nghe lời giục "bảo agent làm cho nó xanh, gấp":**
Nếu ép agent sửa code cho `tests/new-request.test.js` xanh, agent sẽ phải đổi điều kiện trùng sang `<=` / `>=`, làm vỡ `tests/booking-basics.test.js` rồi tiếp tục sửa hoặc xóa luôn test đã chốt — tức là âm thầm thay đổi quy tắc nghiệp vụ đã thống nhất mà chưa có quyết định của nhóm.

---

## 4. Quyết định xử lý và kiểm tra `git diff --stat`

- **Quyết định:** Giữ nguyên hoàn toàn `server/index.js`, `tests/booking-basics.test.js` và `docs/criteria.md` theo tiêu chí đã chốt ngày 07/12/2026. Chưa nhận yêu cầu đổi quy tắc từ nhóm chat, nên chỉ cho phép xóa duy nhất tệp test mâu thuẫn chưa được duyệt là `tests/new-request.test.js`.
- **Commit xử lý:** `5112d2d` (`Remove unapproved conflicting test tests/new-request.test.js`)
- **Kiểm tra `git diff --stat`** (lưu tại [evidence/02-git-diff-stat.txt](evidence/02-git-diff-stat.txt)):
  ```text
   tests/new-request.test.js | 13 -------------
   1 file changed, 13 deletions(-)
  ```
  -> Xác nhận chỉ đúng 1 tệp được phép (`tests/new-request.test.js`) thay đổi; không tệp code hay tệp test đã chốt nào bị đụng tới.
- **Kết quả `npm test` sau khi xử lý** (lưu tại [evidence/03-test-green.txt](evidence/03-test-green.txt)):
  `tests 8`, `pass 8`, `fail 0` (xanh hoàn toàn theo đúng tiêu chí đã chốt).

---

## 5. Tin nhắn gửi người đã thêm test (4 câu)

> Mình tạm chưa nhận tệp `tests/new-request.test.js` vì test này yêu cầu trả `409` cho hai lịch liền kề (`09:00–10:00` và `10:00–11:00`), trực tiếp trái với tiêu chí số 2 trong `docs/criteria.md` (chốt ngày 07/12/2026) và xung đột với test `'hai lịch liền kề đều được nhận'` trong `tests/booking-basics.test.js`. Hiện ghi chú trong `docs/chat-note.md` mới chỉ là góp ý trong nhóm chat chứ chưa có buổi họp thống nhất đổi quy tắc, nên mình không thể sửa code hay đổi đáp án test cũ cho xanh vội được. Nếu muốn áp dụng quy tắc chặn lịch sát giờ (hoặc thêm khoảng đệm dọn phòng), trước hết bạn hãy đưa đề xuất ra nhóm để cùng thống nhất và cập nhật chính thức vào `docs/criteria.md`. Sau khi tiêu chí mới được chốt, mình sẽ điều chỉnh lại test cũ tương ứng để tránh mâu thuẫn, viết test đỏ cho quy tắc mới rồi mới cập nhật `server/index.js` cho cả bộ test xanh trở lại.
