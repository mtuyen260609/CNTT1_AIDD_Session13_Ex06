# Session 13 — Bài 06: Gom đoạn đọc dữ liệu bị chép ba lần

Thư mục này là gốc repository nộp lại `CNTT1_AIDD_Session13_Ex06`.

Ba đường API đặt lịch, hủy lịch và đổi giờ dùng chung `readJsonBody` trong `server/index.js`. Tham số `allowEmpty` giữ cách xử lý body rỗng riêng của từng đường.

## Tệp để chấm bài

| Nội dung | Tệp |
|---|---|
| Giải thích refactor, quy trình và bảng đối chiếu | [answers.md](answers.md) |
| Nhật ký giao agent, điền theo mẫu trong gói bài | [ai-log.md](ai-log.md) |
| Phản hồi trước và sau refactor | [before.txt](before.txt), [after.txt](after.txt) |
| Đầu ra lệnh và kiểm tra tính toàn vẹn | [evidence/](evidence/) |

## Chạy kiểm chứng trên bản nộp

Cần Node.js từ 22.13 trở lên và Git. Mở terminal tại thư mục chứa tệp này:

```powershell
npm test
node scripts/capture-responses.js after.txt
git diff --no-index before.txt after.txt
```

Lệnh `git diff --no-index` không in khác biệt và trả mã `0` khi hai tệp giống nhau. `answers.md` giải thích cách tái hiện cả bước trước refactor từ commit gốc. Các lệnh API dùng cơ sở dữ liệu tạm do test helper tạo, không dùng `server/data.db`.

## Chạy ứng dụng

```powershell
npm ci
npm run server
```

Mở terminal thứ hai tại cùng thư mục:

```powershell
npm run dev
```

Giao diện dùng cổng `5190`, API dùng cổng `5191`.

## Đưa bản bổ sung lên repository đã nộp

Sau khi kiểm tra commit và đăng nhập GitHub trên máy cá nhân:

```powershell
git status
git log --oneline -3
git push origin main
```

Mở repository trên GitHub, kiểm tra có `answers.md`, `ai-log.md`, `evidence/`, `before.txt`, `after.txt` và mã nguồn, đặt quyền Public rồi nộp lại link repository trên LMS trước **07:00 ngày 31/12/2026 (giờ Việt Nam)**.
