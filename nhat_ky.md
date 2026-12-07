# Nhật ký P3. Phản biện báo cáo tuần do agent viết

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `src/filters.js` dòng 9 `t.due <= today` | Sửa | Việc có hạn đúng hôm nay chưa quá hạn; đổi `<=` thành `<` như ứng dụng cuối Lesson 03. | Trước: `npm test` 2 fail (`'T1,T2' !== 'T1'`, tiêu đề `2 quá hạn`). Sau: 4 pass. |
| `src/report.js` dòng 9 `tasks.sort(...)` | Sửa | `sort` đổi thứ tự danh sách gốc mà màn hình lịch sử dùng, và gọi `localeCompare` trên `due: null` thì lỗi. Thay bằng `filter` ra mảng mới (bỏ việc đã xong, chưa có hạn, trước hôm nay) rồi mới sắp. | Trước: `node thu_bao_cao.js` báo `TypeError ... report.js:9`; lệnh `node -e` với danh sách A, B in `B,A`. Sau: in `A,B`, "Trước" và "Sau" đều `T1,T2,T3`. |
| `src/report.js` dòng 10 `sorted.find(t => !t.done && t.due >= today)` | Sửa | Điều kiện đúng yêu cầu (chưa xong, từ hôm nay trở đi) nên giữ ý, chuyển vào `filter` dòng 9; dòng 10 lấy phần tử đầu sau khi sắp. | `node thu_bao_cao.js` sau sửa: `Gần nhất: Họp nhóm`. |
| `src/tasks.js` dòng 5 thêm T4 | Loại bỏ | Ngoài phạm vi: todo-app phải giữ đúng dữ liệu T1–T3 của Lesson 03, báo cáo không cần thêm việc. | Trước: `node thu_bao_cao.js` in `Trước: T1,T2,T3,T4`. Sau: `T1,T2,T3`, `npm test` 4 pass. |
| `src/report.js` dòng 5–8 | Giữ | Ngày hôm nay lấy bằng `todayLocal` (giờ máy); đếm đã xong, quá hạn (dùng lại `overdue`), chưa có hạn (`!t.due`) đúng yêu cầu. | `node thu_bao_cao.js`: `Tổng 3 · Xong 1 · Quá hạn 1 · Chưa có hạn 0`. |
| `src/report.js` dòng 11–12 | Giữ | Dòng báo cáo đủ 5 mục chị Linh cần, có trường hợp không còn việc nào (`không có`). | `node thu_bao_cao.js` in đúng một dòng báo cáo như trên. |
| `src/app.js` dòng 3 và 6 | Giữ | Đưa báo cáo tuần ra màn hình ứng dụng, đúng phạm vi. | `node src/app.js` in tiêu đề và dòng báo cáo, không lỗi. |
| Báo cáo của agent "Đã thêm báo cáo tuần" | Không nhận | Agent báo xong nhưng chưa chạy test và chạy thử: 2 test hỏng, báo cáo bị lỗi khi chạy. | `npm test` bản agent: 2 fail; `node thu_bao_cao.js`: `TypeError`. |
