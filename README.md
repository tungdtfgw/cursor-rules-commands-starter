# Demo Cursor Rules & Commands

Project demo về cách sử dụng Cursor Rules và Commands để chuẩn hóa quy trình phát triển và tự động hóa các tác vụ Git.

## Cấu trúc Project

```
.cursor/
  ├── rules/          # Các luật phát triển
  │   ├── 00-general.mdc    # Luật chung (luôn áp dụng)
  │   ├── 01-backend.mdc    # Luật cho backend
  │   └── 02-frontend.mdc   # Luật cho frontend
  └── commands/      # Các lệnh tự động
      ├── branch.md         # Tạo branch mới
      ├── commit.md         # Commit thay đổi
      ├── merge.md          # Merge branch vào main
      ├── new-project.md    # Khởi tạo project mới
      ├── pull.md           # Pull code từ remote
      ├── push.md           # Push code lên remote
      └── test-browser.md   # Test tính năng bằng browser
```

## Rules (Luật phát triển)

### 00-general.mdc
Luật chung luôn được áp dụng, bao gồm:
- Cấu trúc dự án chuẩn (PHẢI TÙY CHỈNH THEO NHU CẦU CỦA DỰ ÁN)
- Quy trình lưu bug vào `common_errors.md`
Cấu trúc của dự án cũng cần được cập nhật thường xuyên trong quá trình phát triển.

### 01-backend.mdc
Luật tham khảo cho backend. PHẢI TÙY CHỈNH THEO NHU CẦU CỦA DỰ ÁN.

### 02-frontend.mdc
Luật tham khảo cho frontend. PHẢI TÙY CHỈNH THEO NHU CẦU CỦA DỰ ÁN.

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
**Lưu ý:** Chỉ dùng khi project chưa có file/thư mục ngoài `.cursor` và `README.md`.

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

## Cách sử dụng

1. **Rules:** Tự động áp dụng khi làm việc. Luật chung (00-general) luôn áp dụng, luật backend/frontend chỉ áp dụng khi làm phần tương ứng.

2. **Commands:** Gọi bằng cách nhập `/tên-command` trong chat với Cursor AI. Ví dụ: `/commit`, `/merge`, `/branch feature-login`.

## Lưu ý

- Rules giúp đảm bảo code nhất quán và tuân thủ best practices
- Commands tự động hóa các tác vụ Git thường dùng, giảm lỗi thủ công
- Có thể tùy chỉnh rules và commands theo nhu cầu dự án
