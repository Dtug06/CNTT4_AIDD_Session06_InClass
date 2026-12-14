## Lệnh
- Chạy API: `npm start`.
- Chạy test: `npm test`.
- Kiểm đầy đủ test và tên: `npm run check`.

## Cấu trúc thư mục
- `src/server.js` chứa bảng `routes` và khai báo route.
- `src/routes/devices.js` chứa các hàm xử lý route thiết bị.
- `src/lib/text.js` chứa `normalizeCode`, `compareCode`, `sameName`.
- `src/lib/reply.js` chứa `reply`, `replyError`, `readBody`.
- `src/store/device_store.js` đọc và ghi dữ liệu thiết bị.
- `test/start_server.js` khởi động server test với dữ liệu tạm.
- `scripts/check_names.js` kiểm tra tên trong repo.

## Quy ước code
- Tên tệp JavaScript và test dùng chữ thường, nối bằng gạch dưới, ví dụ `device_store.js`, `devices.test.js`.
- Đoạn đường dẫn API dùng chữ thường và gạch ngang, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route bắt đầu bằng `on`, ví dụ `onListDevices`, và khai báo trong `routes`.
- Dùng `normalizeCode`, `compareCode`, `sameName` khi cần chuẩn hóa mã, sắp xếp mã hoặc so tên người.
- Trả thành công bằng `reply` theo dạng `{ ok: true, data }`; trả lỗi bằng `replyError` theo dạng `{ ok: false, code, message }`.

## Không được làm
- Không sửa tay hoặc ghi dữ liệu thử vào `data/devices.json`: đây là sổ mượn thật, test dùng bản sao.
- Không sửa `scripts/check_names.js` để bỏ qua lỗi: sửa các tên vi phạm quy ước.
- Không cài thêm gói npm: dự án dùng Node thuần.
- Không tự commit thay Nam: Nam cần đọc diff trước khi commit.
