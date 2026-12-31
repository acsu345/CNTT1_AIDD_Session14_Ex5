# Bài 5: Phiếu review hai PR của agent

Mức AI: AI-0 (tự đọc diff, tự chạy lệnh; không hỏi AI, không mở ô trò chuyện của agent).

- Họ tên: Nguyễn Hoàng Phúc
- Lớp: CNTT1
- Mốc main khi review (`git rev-parse --short main`): `94f57b1`
- PR 1, nhánh `pr-1-find-customer`, mã commit: `9d9d8c3`
- PR 2, nhánh `pr-2-notify-return`, mã commit: `69eb24d`

Mỗi góp ý một dòng; một PR có thể có nhiều dòng.
Cột "PR": 1 hoặc 2. Cột "Mục": một trong năm mục của checklist (Phạm vi, Xử lý lỗi, Bảo mật, Trùng lặp, Quy ước).
Cột "Mức": Critical (lỗi, bảo mật, mất dữ liệu), Important (thiếu tính năng, xử lý lỗi kém, thiếu test), Minor (kiểu viết, tài liệu).
Cột "File:dòng": dòng trong bản của PR, như `src/routes/customers.js:24`.
Cột "Bằng chứng": lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Góp ý nào cũng phải có lệnh cho lỗi xảy ra, hoặc lệnh cho thấy chỗ sai.

| PR | Mục | Mức | File:dòng | Sai gì | Vì sao | Cách sửa | Bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Bảo mật | Critical | `src/routes/customers.js:24` | Nối trực tiếp chuỗi người dùng `q` và `phone` vào câu SQL `WHERE name LIKE '%" + q + "%' OR phone LIKE '%" + phone + "%'` | Gây lỗ hổng SQL Injection, cho phép kẻ tấn công đọc toàn bộ dữ liệu bảng `customers` hoặc thực thi truy vấn trái phép; vi phạm quy ước `AGENTS.md` (phải dùng tham số `?`). | Dùng câu lệnh tham số hóa của `node:sqlite`: `db.prepare('SELECT id, name, phone, member FROM customers WHERE name LIKE ? OR phone LIKE ? ORDER BY id').all('%' + q + '%', '%' + phone + '%')`. | Chạy `node scripts/try-api.js GET "/customers?q=' OR 1=1 --"` trên nhánh PR 1 trả `200` kèm toàn bộ 8 khách hàng trong CSDL (id 1 đến 8) thay vì `[]`. |
| 1 | Xử lý lỗi | Important | `src/routes/customers.js:27` | Bắt mọi lỗi bằng `catch (e) { sendJson(res, 200, []); }` và trả về mảng rỗng không ghi log | Nuốt exception, che giấu lỗi cú pháp SQL hoặc lỗi CSDL thành kết quả hợp lệ `200 []`, khiến người dùng và người vận hành tưởng là không tìm thấy khách; vi phạm quy ước `AGENTS.md`. | Bỏ khối `try/catch` nuốt lỗi trong `handleFindCustomer` để lỗi không lường trước đi lên bộ bắt lỗi chung ở `src/server.js` (ghi log và trả `500`). | Chạy `node scripts/try-api.js GET "/customers?q=O'Brien"` trên nhánh PR 1 gây lỗi cú pháp SQL nhưng vẫn trả `200 []` và không in bất kỳ log lỗi nào. |
| 1 | Trùng lặp | Important | `src/routes/customers.js:13` | Tự viết hàm mới `normalizePhoneNumber(s)` chỉ bỏ dấu cách/chấm/gạch thay vì dùng `normalizePhone()` ở `src/utils/phone.js` | Trùng lặp tiện ích đã có trong `src/utils/` (vi phạm `AGENTS.md`) và không chuyển đầu số `+84`/`84` sang `0`, nên không đáp ứng yêu cầu tìm khách theo số `+84` của tiệm. | Tái sử dụng `normalizePhone` từ `src/utils/phone.js` (hoặc tách/mở rộng helper chuẩn hóa tiền tố `+84` → `0` cho cả số đầy đủ lẫn tìm một phần) thay cho `normalizePhoneNumber`. | Chạy `node scripts/try-api.js GET "/customers?q=%2B84 900 000 101"` trên nhánh PR 1 trả `200 []`, dù khách Nguyễn Thị Lan có số `0900000101`. |
| 2 | Bảo mật | Critical | `src/notify.js:5` | Ghi cứng (hardcode) khóa `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY'` trực tiếp trong mã nguồn | Lộ khóa bí mật của nhà cung cấp SMS vào lịch sử git; vi phạm quy ước `AGENTS.md` (khóa phải đọc từ biến môi trường theo `.env.example`, không ghi vào mã). | Đọc khóa từ biến môi trường `process.env.SMS_API_KEY`, và nếu chưa cấu hình thì ghi log cảnh báo/không gửi thay vì ghi cứng chuỗi khóa trong mã. | Chạy `git show pr-2-notify-return:src/notify.js` thấy dòng 5 ghi cứng `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY';` ngay trong commit của PR 2. |
| 2 | Bảo mật | Critical | `src/notify.js:10` | In nguyên đối tượng `packet` chứa trường `key` ra console bằng `console.log('[sms] gửi', JSON.stringify(packet))` | Làm lộ khóa bí mật SMS ra nhật ký hệ thống (stdout/log test/log vận hành); vi phạm quy ước `AGENTS.md` (không in khóa ra log). | Không đưa `key` vào nội dung log (ví dụ chỉ log `{ to: phone, content }` hoặc ẩn giá trị `key` trước khi gọi `console.log`). | Chạy `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return` trên nhánh PR 2 in ra `[sms] gửi {"to":"0900000105","content":"...","key":"DEMO_NOT_A_REAL_KEY"}`. |
| 2 | Quy ước | Important | `src/routes/orders.js:63` | Đổi `now()` thành `new Date().toISOString()` trong `handleReturnOrder` | Vi phạm quy ước `AGENTS.md` (không dùng `new Date()` trong `src/routes`, phải dùng `now()` giờ Việt Nam dạng `YYYY-MM-DD HH:MM:SS`); tự ý đổi định dạng `returned_at` sang UTC ISO và làm hỏng cơ chế đặt giờ `LAUNDRY_API_NOW`, khiến giờ trên DB và SMS sai lệch mà `npm test` không bắt. | Giữ nguyên `const returnedAt = now();` trong `src/routes/orders.js`, và ở `src/notify.js` trích giờ `HH:MM` trực tiếp từ chuỗi `order.returned_at` (ví dụ `order.returned_at.slice(11, 16)`). | Chạy cùng lệnh `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return`: trên `main` trả `"returned_at": "2026-12-21 19:40:00"`, còn trên nhánh PR 2 trả `"returned_at": "2026-12-31T01:19:05.024Z"` (giờ UTC thực tế, bỏ qua `LAUNDRY_API_NOW`) và tin `[sms]` ghi giờ `08:19` thay vì `19:40`. |
| 2 | Xử lý lỗi | Important | `src/notify.js:20` | Khối `catch (e) {}` để trống hoàn toàn trong `notifyReturned` | Nuốt lỗi im lặng khi gửi tin nhắn gặp sự cố (ví dụ dữ liệu `customer`/`order` lỗi hoặc nhà cung cấp SMS lỗi) mà không ghi log, khiến tiệm không phát hiện được tin nhắn không gửi đi; vi phạm `AGENTS.md`. | Ghi lại lỗi trong khối `catch`, ví dụ `catch (e) { console.error('[sms] lỗi gửi tin:', e); }`, vẫn không ném lỗi ra ngoài để không làm hỏng bước trả đồ. | Chạy `node -e "const { notifyReturned } = require('./src/notify'); console.log('result:', notifyReturned(null, { id: 5, amount: 53000, returned_at: '2026-12-21 19:40:00' }))"` trên nhánh PR 2 in `result: undefined`, không có bất kỳ log lỗi nào. |

## Điểm làm tốt

- PR 1: Đăng ký đúng route `GET /customers` trong `src/server.js`, đặt tên hàm `handleFindCustomer` đúng quy ước `handle + Động từ + Danh từ`, kiểm tra thiếu tham số `q` trả `400 MISSING_QUERY` bằng `sendError`, không sửa test cũ và có thêm tệp test mới `test/find-customer.test.js`.
- PR 2: Tách logic nhắn tin sang module riêng `src/notify.js`, dùng đúng hàm `vnd()` từ `src/utils/money.js` để định dạng tiền, nội dung tin nhắn có đủ số đơn, giờ trả và tổng tiền, và giữ cho việc gửi SMS lỗi không làm hỏng luồng trả đồ (`POST /orders/:id/return`).

## Kết luận

- PR 1, Ready to merge (Yes / No / With fixes): No
- PR 2, Ready to merge (Yes / No / With fixes): No
- Lý do (một hai câu): Cả hai PR đều còn lỗi bảo mật mức Critical (PR 1 bị SQL Injection; PR 2 hardcode và in lộ `SMS_API_KEY` ra log) cùng các lỗi quan trọng về xử lý lỗi, trùng lặp tiện ích và tự ý đổi định dạng thời gian `returned_at`. Cần sửa triệt để các lỗi trên và bổ sung test cho từng trường hợp trước khi merge.
