# Design

## Context

`task-app/` hiện chỉ chứa thư mục `openspec/`, chưa có mã nguồn hay cấu hình build. Xem `proposal.md` để biết động lực và `specs/task-creation/spec.md` để biết yêu cầu hành vi. Stack đã được chốt với người dùng: Node.js + Express cho backend và React + Vite cho frontend.

## Goals / Non-Goals

**Goals:**

- Cấu trúc dự án rõ ràng, tách biệt backend và frontend trong `task-app/server` và `task-app/client`.
- Validate tiêu đề nhất quán ở cả client và server; server là nơi quyết định cuối cùng.
- Có test tự động cho hành vi API và giao diện theo các scenario trong spec.

**Non-Goals:**

- Không thêm cơ sở dữ liệu hay lưu trữ bền vững; task chỉ nằm trong bộ nhớ tiến trình server.
- Không thêm endpoint đọc danh sách (`GET /tasks`), xóa, sửa, hay đăng nhập/phân quyền.
- Không cấu hình triển khai production (Docker, reverse proxy, serve static từ Express) trong thay đổi này.
- Không hỗ trợ đa ngôn ngữ hay giao diện responsive nâng cao.

## Decisions

- **Backend Express tách `app` khỏi `listen`**: đặt ứng dụng Express trong `server/src/app.js` (hoặc `.ts`) và điểm khởi động trong `server/src/index.js`. Lý do: cho phép test bằng Supertest mà không mở cổng thật. Phương án khác là test qua HTTP thật nhưng chậm và dễ xung đột cổng.
- **Lưu task trong bộ nhớ**: một module `server/src/taskStore.js` giữ mảng task và cấp `id` bằng `crypto.randomUUID()`. Lý do: phạm vi thay đổi chỉ cần tạo task, không yêu cầu lưu trữ lâu dài. Phương án khác là SQLite/JSON file nhưng thêm độ phức tạp không cần thiết.
- **Validate phía server là nguồn sự thật**: hàm `validateTitle` trim chuỗi, từ chối rỗng (trả `error` nói tiêu đề bắt buộc) và từ chối dài hơn 200 ký tự (trả `error` nói giới hạn 200 ký tự). `POST /tasks` trả `400` với `{ "error": string }`; thành công trả `201` với `{ "id", "title" }`. Lý do: client có thể bị bỏ qua; lỗi JSON phản hồi thống nhất dễ hiển thị.
- **Client validate trước khi gửi**: form dùng chung quy tắc với server (trim, bắt buộc, tối đa 200 ký tự) để báo lỗi ngay và không gọi `fetch` khi đầu vào không hợp lệ; nếu server vẫn trả lỗi thì hiển thị `error` từ phản hồi và giữ nguyên giá trị ô nhập. Lý do: đáp ứng scenario UI và giảm request không cần thiết.
- **Giao tiếp dev bằng Vite proxy**: client gọi đường dẫn tương đối `/tasks`; `vite.config.js` proxy `/tasks` tới `http://localhost:3001`. Lý do: tránh cấu hình CORS và giữ mã client đơn giản. Phương án khác là thêm `cors` middleware nhưng không cần khi dùng proxy.
- **Không thêm thư viện quản lý state**: React `useState` cục bộ giữ danh sách task được append từ phản hồi `201`. Lý do: quy mô nhỏ; Redux/Zustand là thừa.
- **Testing**: backend dùng Vitest + Supertest, reset store giữa các test để cô lập; frontend dùng Vitest + React Testing Library + `@testing-library/user-event`, mock `global.fetch`. Lý do: phù hợp hệ sinh thái Vite và kiểm tra được đúng hành vi quan sát trong spec.

## Risks / Trade-offs

- [Task mất khi khởi động lại server] → Chấp nhận trong phạm vi thay đổi; ghi rõ là non-goal, có thể bổ sung lưu trữ ở thay đổi sau.
- [Test backend dùng chung state toàn cục gây nhiễu nhau] → Cung cấp hàm `resetTaskStore()` cho test gọi trong `beforeEach`.
- [Quy tắc validate bị lệch giữa client và server] → Viết test cùng biên 0/200/201 ký tự cho cả hai phía; server vẫn kiểm tra lại.
- [Tiếng Việt có dấu và đếm ký tự] → Dùng `String.prototype.length` (đơn vị UTF-16 code unit) nhất quán ở cả client và server; ghi rõ trong test biên.

## Migration Plan

Dự án chưa có mã nguồn nên không cần migration. Triển khai gồm: tạo hai package `server` và `client`, cài dependencies, chạy test, rồi chạy dev server để kiểm tra thủ công. Rollback: xóa hai thư mục mới và các file cấu hình liên quan.
