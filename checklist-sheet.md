# Bài 1: Đọc diff PR 1 theo checklist năm mục

- Họ tên: Nguyễn Minh Hoàng
- Lớp: CNTT3

Mức AI: AI-0 (tự đọc, không hỏi AI). Bài này chỉ đọc và viết, không cần dựng repo.

**Trong thư mục này:** `pr-1-description.md` (việc tiệm nhờ, lời giao, lời báo của agent), `pr-1.diff` (diff của PR 1), `pr-1-files/` (ba tệp của PR 1 bản đầy đủ, mở trong trình soạn thảo để xem số dòng), `AGENTS.md` (quy ước của dự án), `main-files/src/utils/` (hàm tiện ích có sẵn trên `main`), `check-sheet.js` (công cụ kiểm hình thức phiếu).

## Phần A. Checklist năm mục

Cột "Kết luận" ghi đúng `Đạt` hoặc `Có góp ý`.
Dòng `Có góp ý`: cột "File:dòng" ghi dạng `src/routes/customers.js:24` (số dòng trong `pr-1-files/`); cột "Điều bị trái" chép câu của `AGENTS.md` hoặc của lời giao mà PR làm trái; cột "Sai gì" viết một câu.
Dòng `Đạt`: cột "Sai gì" ghi một câu vì sao đạt (ví dụ "chỉ thêm đúng route được giao"); hai cột giữa để `-`.

| Mục | Kết luận | File:dòng | Điều bị trái | Sai gì |
|---|---|---|---|---|
| Phạm vi | Đạt | - | - | Chỉ thêm đúng route `GET /customers`, hàm `handleFindCustomer` và tệp test mới, không sửa hành vi cũ. |
| Xử lý lỗi | Có góp ý | src/routes/customers.js:28 | Lỗi trả bằng `sendError(res, status, code, message)`; không nuốt lỗi: không để `catch` rỗng, không đổi lỗi thành mảng rỗng hay `null`; lỗi không lường trước thì để `src/server.js` ghi log và trả 500 | Khối `catch (e)` nuốt lỗi truy vấn và trả `200` với mảng rỗng `[]` thay vì để `src/server.js` ghi log và trả `500`. |
| Bảo mật | Có góp ý | src/routes/customers.js:24 | Câu SQL luôn dùng tham số `?` của node:sqlite: `db.prepare('SELECT ... WHERE id = ?').get(id)`; không nối chuỗi người gõ vào câu SQL | Nối trực tiếp chuỗi `q` và `phone` từ người dùng vào câu SQL thay vì dùng tham số `?`, gây lỗ hổng SQL injection. |
| Trùng lặp | Có góp ý | src/routes/customers.js:13 | Số điện thoại chuẩn hóa bằng `normalizePhone()`; tiền in ra bằng `vnd()`; trước khi viết hàm mới, tìm trong `src/utils/` xem đã có chưa | Tự viết hàm `normalizePhoneNumber` mới thay vì tìm và tái sử dụng `normalizePhone()` đã có sẵn trong `src/utils/phone.js`. |
| Quy ước | Đạt | - | - | Hàm xử lý route `handleFindCustomer` đặt đúng mẫu `handle + Động từ + Danh từ` và các trường JSON viết `snake_case`. |

## Phần B. Câu nào trong lời báo của agent cần kiểm

Chọn hai câu trong mục "Lời báo của agent" của `pr-1-description.md` mà em chưa tin. Mỗi câu ghi lệnh em sẽ chạy để kiểm (trong dấu backtick, ví dụ `node scripts/try-api.js GET "/customers?q=Lan"`) và điều em đoán sẽ thấy. Bài này không bắt chạy lệnh.

| Câu trong lời báo | Lệnh sẽ chạy để kiểm | Em đoán sẽ thấy |
|---|---|---|
| Xử lý lỗi đầy đủ: thiếu q trả 400 MISSING_QUERY, lỗi truy vấn không làm sập máy chủ. | `node scripts/try-api.js GET "/customers?q=a'"` | Dấu nháy đơn làm lỗi câu SQL nối chuỗi, nhưng khối `catch` nuốt lỗi và trả về HTTP `200 []` thay vì để máy chủ ghi log và trả `500`. |
| Tìm theo tên hoặc số điện thoại, có chuẩn hóa số điện thoại (bỏ dấu cách, dấu chấm, dấu gạch). | `node scripts/try-api.js GET "/customers?q=%2B84900000103"` | Trả về HTTP `200 []` không tìm ra khách, vì `normalizePhoneNumber` không đổi đầu `+84` thành `0` như `normalizePhone()` trong `src/utils/phone.js`. |

## Phần C. Kết luận

- Ready to merge (Yes / No / With fixes): With fixes
- Lý do (một câu): PR làm đúng phạm vi được giao nhưng chưa thể merge ngay vì còn lỗi SQL injection do nối chuỗi, khối `catch` nuốt lỗi trả `200 []`, và tự viết lại hàm chuẩn hóa số điện thoại thay vì dùng `normalizePhone()` trong `src/utils/phone.js`.

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-sheet.js checklist-sheet.md`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mỗi dòng `Có góp ý` chỉ đúng một dòng mã, mở `pr-1-files/` thấy đúng chỗ đó.
- [ ] Cột "Điều bị trái" là câu có thật trong `AGENTS.md` hoặc lời giao, không phải ý của em.
- [ ] Còn mục `Bảo mật` là `Có góp ý` thì kết luận không thể là `Yes`.
