# Proposal

## Why

Hiện tại người dùng chưa có cách nào để tạo task mới trong ứng dụng task-app. Cần một luồng tạo task tối giản ngay trên giao diện và một API tương ứng để các thành phần khác có thể sử dụng, đồng thời đảm bảo dữ liệu tiêu đề luôn hợp lệ ngay từ đầu vào.

## What Changes

- Thêm giao diện tạo task gồm một ô nhập tiêu đề và nút **"Thêm"**.
- Thêm endpoint `POST /tasks` nhận `{ "title": string }`, trả về task vừa tạo với HTTP `201`.
- Tiêu đề là bắt buộc: bỏ qua khoảng trắng đầu/cuối; rỗng hoặc chỉ toàn khoảng trắng bị từ chối.
- Tiêu đề tối đa 200 ký tự (tính sau khi trim); vượt quá bị từ chối.
- Khi đầu vào không hợp lệ: API trả `400` kèm thông tin lỗi; giao diện hiển thị thông báo lỗi tương ứng và không gửi/ghi nhận task.
- Khi tạo thành công: giao diện xóa ô nhập, hiển thị task vừa tạo trong danh sách task trên trang.

## Capabilities

### New Capabilities

- `task-creation`: Hành vi tạo task mới từ giao diện (ô nhập tiêu đề + nút "Thêm") và qua API `POST /tasks`, bao gồm kiểm tra tiêu đề bắt buộc, giới hạn 200 ký tự, phản hồi lỗi và hiển thị task vừa tạo.

### Modified Capabilities

Không có.

## Impact

- Tạo mới mã nguồn trong `task-app/`: backend Node.js + Express phục vụ `POST /tasks`, frontend React + Vite với form tạo task.
- Thêm cấu hình build và test cho backend (Vitest + Supertest) và frontend (Vitest + React Testing Library).
- Chưa có code ứng dụng hiện hữu nên không có hành vi cũ nào bị thay đổi.
- Chưa có nhu cầu lưu trữ bền vững; dữ liệu task chỉ tồn tại trong bộ nhớ tiến trình server ở phạm vi thay đổi này.
