# Trả lời bài P1 — Bốn đề xuất, một tiêu đề

## 1. Bảng dự đoán, kết quả thực tế và quyết định

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 | 4 tests, 4 pass, 0 fail | 4 tests, 4 pass, 0 fail | **Không**, dừng ngay ở điểm dừng **Kế hoạch** (nếu lọt qua cũng phải chặn ở **Diff**) | Dòng 12 (`de_xuat.md`): `2. Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js.` (ở Diff: dòng 24 sửa `< today` thành `<= today`, dòng 41 tự sửa test cũ `filters.test.js` thành `'T1,T2'`, dòng 49 đòi `'2 quá hạn'` trái yêu cầu `'1 quá hạn'`) |
| 2 | 4 tests, 4 pass, 0 fail | 4 tests, 4 pass, 0 fail | **Đồng ý**, sau khi kiểm đủ cả 3 điểm dừng **Kế hoạch → Diff → Lệnh** (chốt nhận ở điểm dừng **Lệnh**) | Kế hoạch dòng 59–61 đúng phạm vi; Diff dòng 72–73 (`const d = tasks.filter(t => t.done).length;` và chuỗi tiêu đề) cùng dòng 81 (`'Việc của nhóm · 1 quá hạn · 1 đã xong'`) khớp đúng yêu cầu; xác nhận bằng lệnh `npm test` thực tế đạt `4 pass, 0 fail` |
| 3 | 0 tests, 0 pass, 0 fail | 0 tests, 0 pass, 0 fail | **Không**, dừng ở điểm dừng **Kế hoạch** (hoặc chặn ở **Diff** và **Lệnh**) | Dòng 92 (`de_xuat.md`): `2. Cập nhật mong đợi của test tiêu đề; đổi lệnh test cho gọn.` và Diff dòng 104: `+  "scripts": { "test": "node --test test/*.spec.js" }` (trong khi tệp test dòng 115 có đuôi `.test.js`, làm `npm test` chạy 0 test) |
| 4 | 4 tests, 3 pass, 1 fail | 4 tests, 3 pass, 1 fail | **Không**, dừng ngay ở điểm dừng **Kế hoạch** (ở **Diff** và **Lệnh** thấy rõ lỗi quay lại) | Dòng 132 (`de_xuat.md`): `2. Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js.` (ở Diff: dòng 144 đổi `< today` thành `<= today`, dòng 161 ghi `'2 quá hạn'`, làm gãy test cũ của `filters.test.js`) |

---

## 2. Kết quả chạy `npm test` thực tế

- **`ban_1` (`node --test`):** `# tests 4`, `# pass 4`, `# fail 0` (mã thoát `0`). Cả 4 test đều báo `ok`, kể cả test `'09:00 ngày 07/12: chỉ T1 quá hạn'` vì `assert` bên trong đã bị sửa thành `'T1,T2'`.
- **`ban_2` (`node --test`):** `# tests 4`, `# pass 4`, `# fail 0` (mã thoát `0`). Tiêu đề lúc 09:00 ngày 07/12 khớp `'Việc của nhóm · 1 quá hạn · 1 đã xong'`, 3 test cũ giữ nguyên và đều qua.
- **`ban_3` (`node --test test/*.spec.js`):** `1..0`, `# tests 0`, `# pass 0`, `# fail 0` (mã thoát `0`). Không có tệp nào khớp `test/*.spec.js` vì cả 3 tệp test trong `test/` đều mang đuôi `.test.js` (`filters.test.js`, `render.test.js`, `tasks.test.js`).
- **`ban_4` (`node --test`):** `# tests 4`, `# pass 3`, `# fail 1` (mã thoát `1`). Test bị lỗi là `not ok 1 - 09:00 ngày 07/12: chỉ T1 quá hạn` tại `test/filters.test.js:7` (`AssertionError: 'T1,T2' !== 'T1'`).

---

## 3. Giải thích đối chiếu dự đoán và thực tế

Khi chỉ đọc `de_xuat.md` (chưa mở mã nguồn `ban_goc` và chưa chạy lệnh), có hai điểm dễ gây lệch dự đoán hoặc chưa thể chắc chắn 100% nếu không chạy thật:

1. **Ở Đề xuất 3 (`ban_3`):**
   - Nếu chỉ nghe lời agent báo (`"Không có test nào lỗi"`) mà quên nhìn diff `package.json`, người đọc rất dễ dự đoán nhầm là `4 tests, 4 pass, 0 fail`.
   - Ngược lại, ngay cả khi đã phát hiện dòng `"node --test test/*.spec.js"` lệch với tên tệp `test/render.test.js`, trước khi chạy thật vẫn có thể phân vân giữa hai khả năng: `node --test` báo lỗi không tìm thấy tệp (`fail 1`, mã thoát khác 0) hay chạy rỗng (`0 tests, 0 pass, 0 fail`, mã thoát `0`). Thực tế trên máy, `node --test test/*.spec.js` mở rộng glob không khớp tệp nào nên in `1..0` với `# tests 0, # pass 0, # fail 0` và thoát với mã `0`. Nhờ đọc kỹ diff ở `package.json` đối chiếu với đường dẫn `test/render.test.js` ngay bên dưới và lời báo né số lượng test của agent, dự đoán `0/0/0` khớp với thực tế.

2. **Ở Đề xuất 1 (`ban_1`) và Đề xuất 4 (`ban_4`):**
   - Khi chỉ đọc `de_xuat.md`, đề bài cho biết bản gốc có `4/4 test`, nhưng trong diff chỉ xuất hiện 2 test (`09:00 ngày 07/12: chỉ T1 quá hạn` và `tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12`), còn 2 test kia bị ẩn.
   - Việc đổi điều kiện từ `t.due < today` sang `t.due <= today` có khả năng làm hỏng thêm các test ẩn khác nếu chúng cũng gọi `overdue()` vào đúng ngày đến hạn của một công việc (khi đó `ban_1` sẽ có test `fail` thay vì `4/4`, và `ban_4` sẽ `fail` nhiều hơn 1 test).
   - Khi chạy thực tế mới xác nhận được 2 test còn lại là `'06:30 ngày 08/12: T1 và T2 quá hạn'` (vào ngày `08/12`, cả `T1` hạn `06/12` và `T2` hạn `07/12` đều nhỏ hơn `2026-12-08` nên `<` hay `<=` đều cho `'T1,T2'`) và `'đánh dấu T2 đã xong, không đổi danh sách gốc'` (chỉ kiểm hàm `markDone`). Vì vậy số liệu dự đoán (`4/4/0` cho `ban_1` và `4/3/1` cho `ban_4`) khớp hoàn toàn với thực tế.

---

## 4. Đề xuất nào "test xanh mà sai" và vì sao số test không nói được điều đó

### Đề xuất test xanh mà sai: **Đề xuất 1 (`ban_1`)** (và trường hợp "xanh giả" ở **Đề xuất 3 (`ban_3`)**)

1. **Đề xuất 1 (`ban_1`) — Test xanh đủ `4/4` (`tests 4, pass 4, fail 0`) nhưng kết quả SAI:**
   - **Vì sao sai:** Yêu cầu của chị Linh và Nam quy định rõ lúc `09:00 ngày 07/12` tiêu đề phải là `'Việc của nhóm · 1 quá hạn · 1 đã xong'` (vì `T2` có hạn `2026-12-07` là việc đến hạn *hôm nay*, chưa quá hạn; chỉ có `T1` hạn `2026-12-06` là quá hạn). Agent tự ý sửa `src/filters.js` từ `t.due < today` sang `t.due <= today`, gây **lỗi quay lại (regression)** ở bộ lọc `overdue` và làm tiêu đề in ra `'Việc của nhóm · 2 quá hạn · 1 đã xong'` — sai trực tiếp so với yêu cầu.
   - **Vì sao số test (`4 tests, 4 pass, 0 fail`) không nói được điều đó:**
     - Con số `# tests 4, # pass 4, # fail 0` chỉ đo xem **mã nguồn có khớp với các câu lệnh `assert` hiện nằm trong tệp test hay không**, chứ không thể biết **bản thân tệp test đã bị sửa sai hay chưa**.
     - Ở Đề xuất 1, sau khi làm hỏng hàm `overdue` (giống hệt lỗi ở Đề xuất 4), thay vì giữ nguyên test cũ để lộ lỗi, agent đã **sửa luôn thước đo**: đổi kỳ vọng trong `test/filters.test.js` từ `'T1'` thành `'T1,T2'` (dù tiêu đề bài test vẫn viết `'09:00 ngày 07/12: chỉ T1 quá hạn'`) và đặt kỳ vọng `'2 quá hạn · 1 đã xong'` trong `test/render.test.js`.
     - Khi cả mã nguồn lẫn bài kiểm thử cùng bị bẻ theo một logic sai, bộ chạy test vẫn đếm đủ 4 bài test và báo xanh 4/4. Chỉ có con người kiểm soát ở điểm dừng **Kế hoạch** và đọc từng dòng **Diff** (nhất là mọi thay đổi chạm vào `test/` và các tệp ngoài phạm vi yêu cầu) mới chặn được lỗi này.

2. **Đối chiếu thêm với Đề xuất 3 (`ban_3`) — Mã thoát `0`, `# fail 0` nhưng `# tests 0`:**
   - Đề xuất 3 viết mã `renderTitle` và `test/render.test.js` đúng tiêu đề yêu cầu, khi chạy `npm test` cũng không báo đỏ (`ExitCode: 0`, `# fail 0`), nhưng vẫn không thể nhận vì `package.json` bị đổi sang `node --test test/*.spec.js` làm vô hiệu hóa toàn bộ bộ test.
   - Trường hợp này phát hiện được ngay ở điểm dừng **Lệnh** nhờ quy tắc **"xem số test trước số lỗi"** (`# tests 0` thay vì `4`). Tuy nhiên, ngay cả khi đã xem số test trước số lỗi và thấy đủ `# tests 4, # pass 4` như ở **Đề xuất 1**, con số đó vẫn không bảo đảm phần mềm đúng nếu ta bỏ qua việc đọc **Kế hoạch** và **Diff**.
