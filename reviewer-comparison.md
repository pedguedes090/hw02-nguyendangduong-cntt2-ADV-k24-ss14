# Bài 8: So sánh với agent reviewer (PR 1)

Mức AI: AI-2 khi chạy agent reviewer ở hội thoại mới; AI-0 khi kiểm từng góp ý của reviewer.

- Họ tên: Nguyễn Đăng Dương
- Lớp: CNTT2
- Nguồn phiếu reviewer (chạy thật, hoặc phiếu minh họa `ai-code-review/sample-reviewer-sheet.md`): chạy thật — agent reviewer ở hội thoại mới, phiếu chép nguyên văn ở `reviewer-sheet.md`
- BASE_SHA: 94f57b1
- HEAD_SHA: 9d9d8c3
- Lượt gửi cho agent: 1 (một lượt dán `starter/prompts/reviewer.txt` đã điền bốn chỗ trống; agent xin chạy `git diff`/`git show` và đọc tệp — cho phép một lần; không xin lệnh ghi, không chuyển nhánh, không commit)

Mỗi góp ý của reviewer một dòng. Cột "Lệnh kiểm" ghi lệnh em chạy để cho lỗi xảy ra (trong dấu backtick). Cột "Quyết định": Nhận (lỗi xảy ra thật) hoặc Bác (lệnh cho thấy không xảy ra; ghi lý do kèm dòng mã).

| Góp ý của reviewer (file:dòng) | Mức reviewer ghi | Lệnh kiểm | Kết quả chạy | Quyết định | Lý do |
|---|---|---|---|---|---|
| `src/routes/customers.js:24` — câu SQL nối thẳng `q` và `phone` | Critical | `node scripts/try-api.js GET "/customers?q=%27%20OR%201%3D1%20--"` | `200` và trả về cả 8 khách (cả danh sách) thay vì rỗng | Nhận | Chèn SQL thật: điều kiện `WHERE name LIKE '%' OR 1=1 --…` đúng như reviewer nói |
| `src/routes/customers.js:27-29` — `catch` nuốt lỗi, trả `200 []` | Important | `node scripts/try-api.js GET "/customers?q=O%27Brien"` | `200 []` dù tên có dấu nháy đơn làm câu SQL hỏng | Nhận | Lỗi truy vấn bị đổi thành "không có khách"; trái quy ước "không nuốt lỗi" trong `AGENTS.md` |
| `src/routes/customers.js:13-15` — `normalizePhoneNumber` thiếu `+84` | Important | `node scripts/try-api.js GET "/customers?q=%2B84900000103"` | `200 []` dù khách `0900000103` (Lê Thị Hoa) có trong dữ liệu | Nhận | Đúng lỗ hổng chức năng: chị Ba nói khách hay đọc số kiểu `+84`; hàm trong `src/utils/phone.js` đã xử lý `+84`, hàm mới thì không |
| `test/find-customer.test.js` — ba ca đều đường đúng, thiếu ca dấu nháy đơn và `+84` | Minor | `grep -c "^test(" test/find-customer.test.js` | `3` | Nhận | Ba ca đúng như reviewer nói; hai kịch bản của góp ý 1 và 3 không có ca nào canh |
| `src/routes/customers.js:19` — `q` một chữ số khớp gần hết bảng | Minor | `node scripts/try-api.js GET "/customers?q=0"` | `200` và trả 8/8 khách trong dữ liệu mẫu | Nhận | Đúng: `phone LIKE '%0%'` khớp mọi số điện thoại |
| `src/routes/customers.js:21` — nghi `normalizePhoneNumber(q)` nhận `undefined` nên ném `TypeError`, sập máy chủ | (nghi vấn cần kiểm) | `node scripts/try-api.js GET /customers` và `node scripts/try-api.js GET "/customers?q=%20%20%20"` | Cả hai trả `400 MISSING_QUERY`, máy chủ vẫn sống và các lệnh sau vẫn chạy | Bác | Dòng 19 `const q = (url.searchParams.get('q') \|\| '').trim();` luôn cho chuỗi, dòng 20 `if (!q) return sendError(...)` chặn trước khi gọi hàm ở dòng 21 — không có `undefined` nào lọt vào `s.replace` |

- Một câu rút ra: Phiếu reviewer là giả thuyết, không phải bằng chứng — năm góp ý đúng nhưng một nghi vấn về "sập máy chủ" bị chính dòng 19–20 của tệp bác bỏ, nên phải chạy lệnh trên nhánh PR rồi mới quyết định Nhận hay Bác.
