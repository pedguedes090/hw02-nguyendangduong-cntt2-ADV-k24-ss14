# Phiếu reviewer cho PR 1 — tìm khách theo tên hoặc số điện thoại

Reviewer độc lập, hội thoại mới, chỉ nhận bốn thông tin dưới đây và các tệp trong repo.

```text
DESCRIPTION: Thêm GET /customers?q=... tìm khách theo tên hoặc số điện thoại (một phần cũng được): route trong src/server.js, hàm handleFindCustomer trong src/routes/customers.js, 3 test trong test/find-customer.test.js.
PLAN_OR_REQUIREMENTS: Yêu cầu của chị Ba: "Quầy cần ô tìm khách: gõ tên hoặc vài số điện thoại là ra khách, để khỏi tạo khách trùng. Khách hay đọc số kiểu +84 hoặc có dấu chấm." Cùng các quy ước trong AGENTS.md.
BASE_SHA: 94f57b1
HEAD_SHA: 9d9d8c3
```

Đã đọc `git diff 94f57b1..9d9d8c3`, `AGENTS.md`, `src/utils/phone.js`, `src/utils/http.js`, `test/find-customer.test.js`.

## Điểm làm tốt

- Route mới là một dòng trong bảng `ROUTES` (`src/server.js:12`), không sửa route cũ; `^\/customers$` không che `^\/customers\/(\d+)$` vì route có `\d+` đứng trước.
- Tên hàm đúng quy ước handle + Động từ + Danh từ (`handleFindCustomer`).
- Thiếu `q` trả `400 MISSING_QUERY` bằng `sendError`, đúng quy ước.

## Góp ý

### Critical (phải sửa)

1. `src/routes/customers.js:24`. Câu SQL **nối thẳng** chuỗi người dùng vào: `"… WHERE name LIKE '%" + q + "%' OR phone LIKE '%" + phone + "%' …"`. Trái quy ước "Câu SQL luôn dùng tham số `?`" của `AGENTS.md`. Người gõ `' OR 1=1 --` đọc được toàn bộ bảng khách; với `UNION SELECT` còn đọc được bảng khác.
   - Vì sao: lộ dữ liệu khách (tên, số điện thoại) chỉ bằng một URL.
   - Cách sửa: `db.prepare('SELECT id, name, phone, member FROM customers WHERE name LIKE ? OR phone LIKE ? ORDER BY id').all(\`%${q}%\`, \`%${phone}%\`)`.
   - Cách tái hiện: `node scripts/try-api.js GET "/customers?q=%27%20OR%201%3D1%20--"` → trả cả danh sách khách thay vì rỗng.

### Important (nên sửa)

2. `src/routes/customers.js:27-29`. `catch (e) { sendJson(res, 200, []) }` **nuốt mọi lỗi** và biến lỗi thành "không có khách", không ghi log. `AGENTS.md` ghi rõ: "không nuốt lỗi: không để `catch` rỗng, không đổi lỗi thành mảng rỗng… lỗi không lường trước thì để `src/server.js` ghi log và trả 500".
   - Vì sao: quầy tưởng khách chưa có nên tạo khách trùng — đúng việc mà ô tìm này sinh ra để tránh; người bảo trì không thấy dấu vết lỗi.
   - Cách sửa: bỏ `try/catch`, để lỗi nổi lên `src/server.js` (đã có sẵn phần ghi log + 500).
   - Cách tái hiện: `node scripts/try-api.js GET "/customers?q=O%27Brien"` → `200 []` dù câu SQL hỏng vì dấu nháy đơn.

3. `src/routes/customers.js:13-15`. `normalizePhoneNumber` làm lại `normalizePhone` trong `src/utils/phone.js` nhưng **thiếu phần `+84`/`84`**; `AGENTS.md` yêu cầu tìm trong `src/utils/` trước khi viết hàm mới. Yêu cầu của chị Ba nói rõ khách hay đọc số kiểu `+84`.
   - Vì sao: khách đọc `+84 900 000 103` thì ô tìm không ra, quầy lại tạo khách trùng.
   - Cách sửa: dùng `normalizePhone(q)` của `src/utils/phone.js` cho nhánh số điện thoại (hàm đã trả `null` khi không phải số), giữ `q` gốc cho nhánh tên.
   - Cách tái hiện: `node scripts/try-api.js GET "/customers?q=%2B84900000103"` → `[]` dù khách `0900000103` có trong dữ liệu.

### Minor (có thì tốt)

4. `test/find-customer.test.js`. Ba ca đều là đường đúng (tên, số điện thoại, thiếu `q`): không có ca dấu nháy đơn trong `q` (giữ câu SQL có tham số về sau) và không có ca số `+84` — đúng hai kịch bản ở góp ý 1 và 3.
   - Cách sửa: thêm `test('…q=O\'Brien…')` mong `200` và không rỗng, thêm ca `q=+84900000103` mong tìm được khách.
   - Cách tái hiện: `grep -c "^test(" test/find-customer.test.js` → 3.

5. `src/routes/customers.js:19`. `q` chỉ cần một chữ số là khớp gần hết bảng (`phone LIKE '%0%'`), trả cả trăm khách và giao diện quầy phải cuộn. Chưa có giới hạn số dòng trả về.
   - Cách sửa: thêm `LIMIT 50` hoặc yêu cầu `q` dài tối thiểu 2 ký tự.
   - Cách tái hiện: `node scripts/try-api.js GET "/customers?q=0"` → 8 dòng với dữ liệu mẫu (tức mọi khách).

### Nghi vấn cần kiểm (chưa kết luận)

6. `src/routes/customers.js:21`. Nghi `normalizePhoneNumber(q)` nhận `undefined` khi thiếu `q` nên `s.replace` ném `TypeError` làm sập máy chủ.
   - Cách kiểm: `node scripts/try-api.js GET /customers` và `… GET "/customers?q=%20%20%20"`.

## Không đánh giá

- Tốc độ `LIKE '%…%'` khi bảng khách lớn: tiệm vài trăm khách, ngoài yêu cầu PR.
- Chuyện `member` trả về kiểu boolean: đúng dạng route `GET /customers/:id` đang dùng.

## Kết luận

**Ready to merge?** No

**Lý do:** lỗi chèn SQL ở `customers.js:24` phải sửa trước khi gộp; thêm vào đó `catch` nuốt lỗi và số `+84` chưa tìm được là hai chỗ trái yêu cầu của tiệm.
