# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | tests 11, pass 11, fail 0. |
| `npm run check` | tests 11, pass 11; kiểm tên báo 4 chỗ sai, thoát mã 1. |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| `src/routes/checkList.js` có chữ hoa | 6 | `npm run check` báo tên tệp sai; quy ước dùng chữ thường và gạch dưới. |
| `test/checkList.test.js` có chữ hoa | 6 | `npm run check` báo tên tệp test sai. |
| `/devices/checkList` có chữ hoa | 7 | `npm run check` báo đường dẫn route sai; đọc `src/server.js`. |
| `getCheckList` không bắt đầu bằng `on` | 8 | `npm run check` báo tên hàm xử lý sai. |
| `cleanCode` trùng mục đích với `normalizeCode` | 4, 10 | Đọc `src/routes/checkList.js`, `src/lib/text.js` và `git show HEAD`. Lưu ý cleanCode xóa mọi khoảng trắng còn normalizeCode chỉ bỏ hai đầu. |
| `codeOrder` trùng mục đích với `compareCode` | 4, 10 | Đọc hai tệp trên; cả hai so phần chữ rồi phần số. |

## Quyết định

Quyết định: Trả lại.

Lý do: Test chức năng qua nhưng lệnh kiểm đầy đủ phát hiện bốn lỗi đặt tên. Agent còn viết lại hai hàm xử lý mã đã có; cần đối chiếu khác biệt hành vi trước khi tái sử dụng.

Ghi chú: Bản kiểm thử này được hỗ trợ bởi Codex, không phải lượt làm AI-0.
