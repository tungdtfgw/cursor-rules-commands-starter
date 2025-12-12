# Demo Cursor Rules & Commands

Project demo về cách sử dụng Cursor Rules và Commands để chuẩn hóa quy trình phát triển và tự động hóa các tác vụ Git.

## Cấu trúc Project

```
.cursor/
  ├── rules/               # Các luật phát triển
  │   ├── 00-general.mdc   # Luật chung (luôn áp dụng)
  │   ├── 01-backend.mdc   # Luật cho backend
  │   ├── 02-frontend.mdc  # Luật cho frontend
  │   ├── 03-clean-code.mdc# Clean code (common)
  │   └── 04-design.mdc    # Luật thiết kế DB & sprint
  └── commands/            # Các lệnh tự động
      ├── branch.md        # Tạo branch mới
      ├── commit.md        # Commit thay đổi
      ├── merge.md         # Merge branch vào main
      ├── new-project.md   # Khởi tạo project mới
      ├── pull.md          # Pull code từ remote
      ├── push.md          # Push code lên remote
      ├── test-browser.md  # Test tính năng bằng browser
      ├── learn-by-mistake.md # Ghi lỗi và cách khắc phục
      └── wrap-up.md       # Tổng kết phiên làm việc
```

## Rules (Luật phát triển)

### 00-general.mdc
Luật chung luôn được áp dụng, bao gồm:
- Cấu trúc dự án chuẩn (PHẢI TÙY CHỈNH THEO NHU CẦU CỦA DỰ ÁN)
- Tech stack: NodeJS+Express, React+Vite+Tailwind, Supabase, JWT; không dùng Prisma, dùng bảng `profiles`. (PHẢI TÙY CHỈNH THEO NHU CẦU CỦA DỰ ÁN)
- Cập nhật cấu trúc dự án khi thay đổi file/thư mục.
- Hài hước: luôn thêm dad joke khi trả lời (OK Im just kiding here, delete this if not needed).

### 01-backend.mdc
Luật tham khảo cho backend. PHẢI TÙY CHỈNH THEO NHU CẦU CỦA DỰ ÁN.

### 02-frontend.mdc
Luật tham khảo cho frontend. PHẢI TÙY CHỈNH THEO NHU CẦU CỦA DỰ ÁN.

### 03-clean-code.mdc
Clean code chung: SOLID, tổ chức file/hàm ngắn gọn, DRY, naming rõ, code clarity, maintainability.

### 04-design.mdc
Luật thiết kế cơ sở dữ liệu và sprint: đặt tên bảng/cột/index, chuẩn hóa schema, ràng buộc, Supabase-specific (RLS, không dùng Prisma, bảng profiles), nguyên tắc design theo sprint và tránh over-engineering. PHẢI TÙY CHỈNH THEO NHU CẦU CỦA DỰ ÁN.

## Commands (Lệnh tự động)

### branch
Tạo branch mới từ main cho tính năng hoặc bug fix.
```
/branch tên-branch
```

### commit
Tự động tóm tắt thay đổi và commit với message phù hợp.
```
/commit
```

### merge
Merge branch hiện tại vào main theo quy trình an toàn (kiểm tra conflict, pull main trước, merge, xử lý conflict nếu có).
```
/merge
```

### new-project
Khởi tạo Git cho project mới (xóa git cũ, init mới, commit, push lên remote).
```
/new-project
```
**Lưu ý:** Chỉ dùng khi project chưa có file/thư mục ngoài `.cursor`, `.gitignore` và `README.md`.

### pull
Tự động pull code từ remote, gợi ý cách giải quyết nếu có conflict.
```
/pull
```

### push
Push code lên remote. Kiểm tra branch, cảnh báo nếu push vào main.
```
/push tên-branch
```

### test-browser
Sử dụng Browser để tự động test tính năng vừa tạo/sửa.
```
/test-browser
```

### learn-by-mistake
Ghi nhanh lỗi vừa gặp và cách fix vào `common_errors.md` theo từng loại lỗi.
```
/learn-by-mistake
```

### wrap-up
Đóng gói phiên làm việc: tóm tắt vấn đề/giải pháp (nếu có), cập nhật cấu trúc dự án (chỉ file/thư mục chính mức 1-2).
```
/wrap-up
```

## Cách sử dụng

1. **Rules:** Tự động áp dụng khi làm việc. Luật chung (00-general) luôn áp dụng, luật backend/frontend chỉ áp dụng khi làm phần tương ứng.

2. **Commands:** Gọi bằng cách nhập `/tên-command` trong chat với Cursor AI. Ví dụ: `/commit`, `/merge`, `/branch feature-login`.

## Lưu ý

- Rules giúp đảm bảo code nhất quán và tuân thủ best practices
- Commands tự động hóa các tác vụ Git thường dùng, giảm lỗi thủ công
- Có thể tùy chỉnh rules và commands theo nhu cầu dự án
