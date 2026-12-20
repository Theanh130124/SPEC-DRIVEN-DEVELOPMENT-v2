# Tasks

## 1. Khởi tạo backend Express

- [ ] 1.1 Tạo `task-app/server/package.json` (ES module; scripts `dev`, `start`, `test`; dependencies `express`; devDependencies `vitest`, `supertest`) và `server/src/index.js` khởi động app trên cổng 3001; xác nhận `npm install` thành công và server khởi động được.
- [ ] 1.2 Tạo khung `server/src/app.js` export một Express app và `server/vitest.config.js`; thêm test khói import được app và trả `404` cho route lạ; xác nhận `npm test` trong `server/` xanh.

## 2. Backend: validate, lưu trữ và POST /tasks

- [ ] 2.1 Cài đặt `server/src/validateTitle.js` (trim, bắt buộc, tối đa 200 ký tự, thông báo lỗi rõ ràng) kèm unit test các trường hợp thiếu/không phải chuỗi/rỗng/toàn khoảng trắng/200 ký tự/201 ký tự; xác nhận `npm test` xanh.
- [ ] 2.2 Cài đặt `server/src/taskStore.js` với `createTask(title)` (dùng `crypto.randomUUID()`), `getTasks()`, `resetTaskStore()` và unit test id duy nhất, lưu đúng tiêu đề; xác nhận `npm test` xanh.
- [ ] 2.3 Cài đặt route `POST /tasks` trong `server/src/app.js` (dùng `express.json()`, trả `201` với `{ id, title }` hoặc `400` với `{ error }`) kèm test Supertest cho các scenario: tạo thành công, trim khoảng trắng, biên 200/201 ký tự, tiêu đề rỗng, id khác nhau, không tạo task khi lỗi; xác nhận `npm test` xanh.

## 3. Khởi tạo frontend React + Vite

- [ ] 3.1 Tạo dự án Vite React trong `task-app/client/`, cấu hình proxy `/tasks` tới `http://localhost:3001` trong `vite.config.js`, thêm `vitest`, `jsdom`, `@testing-library/react`, `@testing-library/user-event`, `@testing-library/jest-dom` và setup file; xác nhận `npm install` và `npm run build` thành công.
- [ ] 3.2 Cấu hình script `test` và thêm test khói render `App`; xác nhận `npm test` trong `client/` xanh.

## 4. Frontend: form tạo task và kết nối API

- [ ] 4.1 Cài đặt `client/src/api.js` với `createTask(title)` gọi `POST /tasks` và ném lỗi chứa `error` từ server khi phản hồi không thành công; unit test với `fetch` được mock cho cả trường hợp thành công và lỗi; xác nhận `npm test` xanh.
- [ ] 4.2 Cài đặt `client/src/TaskCreationForm.jsx` (ô nhập tiêu đề + nút "Thêm", validate client bắt buộc/tối đa 200 ký tự, hiển thị lỗi, xóa ô nhập và báo task vừa tạo khi thành công, giữ nguyên giá trị và hiển thị lỗi server khi thất bại) kèm test React Testing Library cho các scenario tương ứng; xác nhận `npm test` xanh.
- [ ] 4.3 Cài đặt `client/src/App.jsx` hiển thị form và danh sách task, append task vừa tạo vào danh sách; viết test tích hợp cho luồng thành công (ô nhập được xóa, tiêu đề xuất hiện trong danh sách) và luồng lỗi (lỗi hiển thị, danh sách không đổi); xác nhận `npm test` xanh.
- [ ] 4.4 Thêm `task-app/README.md` ghi lệnh cài đặt, chạy dev và chạy test cho `server` và `client`; xác nhận mọi lệnh được ghi chép chạy đúng như mô tả.

## 5. Kiểm tra tích hợp

- [ ] 5.1 Chạy toàn bộ test của `server` và `client` cùng `npm run build` của `client`; tất cả xanh.
- [ ] 5.2 Chạy đồng thời server (cổng 3001) và client dev, kiểm tra thủ công: `POST /tasks` hợp lệ trả `201`, tiêu đề rỗng/201 ký tự trả `400`; trên trình duyệt form tạo task hiển thị đúng task mới và các thông báo lỗi, không có lỗi console.
