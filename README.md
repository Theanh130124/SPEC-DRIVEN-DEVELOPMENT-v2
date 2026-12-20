# SPEC-DRIVEN-DEVELOPMENT-v2



(Phát triển dựa trên đặc tả ) + Openspec 

Lý do sử dụng : 

``` 
Khi vide code -> Ví dụ yêu cầu AI phát triển một chức năng đăng nhập -> AI sẽ tồn tại những câu hỏi như , đăng nhập phương thức gì ? có cần jwt ? có lưu thông tin bảo  mât . Lưu vào database thế nào 
... -> Vì thế AI sẽ giả định vào phát triển đăng nhập không hoàn toàn chính xác với ý tưởng 100% -> Vì thế cần phải thống nhất với AI các chức năng cần phát triển mà dev có thể đọc vào chỉnh sửa design.md 
```


Trong repo có thư mục openspec/, trong đó specs/ là "nguồn sự thật" mô tả hành vi hiện tại của hệ thống.
Mỗi thay đổi mới được tạo thành một change proposal trong changes/, gồm các file như proposal.md (vì sao và làm gì), tasks.md (danh sách việc cần làm), đôi khi design.md, cùng các "spec delta" (phần thêm, sửa, xóa so với spec hiện tại).
Quy trình thường là: Proposal → review/chỉnh sửa → Apply (AI code theo tasks) → Archive (gộp delta vào spec chính).
Có CLI (cài qua npm) với các lệnh như openspec init, list, show, validate, archive, và các slash command cho công cụ AI.




Document 

https://openspec.dev/

```
CMD :

npm install -g @fission-ai/openspec@latest

openspec --version

openspec init  -> Enter -> chon cac AI  -> nếu lỡ quên chọn claude (cài claude trên VScode trc) -> openspec init --tools claude


claude -> /openspec ... -> cac tinh nang dc the vao claude -> kiểm tra trong claude có chưa
```

1. SPECIFY :PO nêu ý tưởng AI spec -> PO duyệt
2. CLARIFY :AI hỏi chổ còn mơ hồ -> PO trả lời
3. PLAN :AI chọn cách làm -> Techlead duyệt
4. Checklist : AI soạn câu hỏi spec đã đủ chưa -> nếu còn thiếu thì quay lại 2 đủ thì đi tiếp
5. Tasks :  AI chia thành các việc nhỏ
6. Analyze : AI show spec kế hoặc và việc cần làm
7. Test : AI viết test -> QA duyệt và khóa lại
8. Implement :AI viết code đến khi test chuyển xanh
9. Converge : So code với spec thiếu thì làm tiếp 

<img width="467" height="567" alt="image" src="https://github.com/user-attachments/assets/b3906723-a1ff-4916-bd11-7e87c61f879a" />


openspec/changes/add-task-creation/
├── proposal.md    ← Tại sao làm, làm gì
├── specs/         ← Đặc tả yêu cầu chi tiết (định dạng Given/When/Then)
├── design.md      ← Phương án kỹ thuật
└── tasks.md       ← Danh sách nhiệm vụ triển khai




-> chạy lệnh 

-> Nó sẽ gợi ý thiết kế cho chức năng đó 

```
/openspec:proposal Thêm chức năng task mới: ô nhập tiêu đề + nút "Thêm", POST /tasks, tiêu đề bắt buộc và tối đa 200 ký tự
```