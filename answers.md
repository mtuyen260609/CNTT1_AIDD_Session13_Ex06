# S13 — Bài 06: Gom đoạn đọc dữ liệu bị chép ba lần

## 1. Mục tiêu và phạm vi

Tách phần đọc và phân tích JSON bị lặp ở ba đường API trong `server/index.js` thành hàm `readJsonBody`, đồng thời giữ nguyên mã HTTP, nội dung phản hồi và tác động lên lịch đặt. Không sửa test, không thêm chức năng và không sửa lỗi ngoài phạm vi.

Bài nộp lại bổ sung tài liệu và bằng chứng còn thiếu theo nhận xét chấm bài. Commit refactor riêng đã có trong lịch sử; mã ứng dụng của lần nộp trước được giữ nguyên sau khi kiểm chứng lại.

| Mốc Git | Nội dung |
|---|---|
| `f3a20329bffa7b1094c2318fdd99989e9b701ec5` | `chore: starting point`: bản gốc còn ba đoạn đọc body |
| `ed69b923eddeeba027970a314957a84d19026f13` | `refactor: extract shared readJsonBody helper`: chỉ thay đổi `server/index.js` |
| Commit bổ sung tài liệu sau hai mốc trên | `docs: complete Ex06 resubmission evidence`: README, bảng trả lời, nhật ký, before/after và evidence |

## 2. Cách gom phần lặp

`readJsonBody(request, response, {allowEmpty = false} = {})` đọc các chunk vào chuỗi `raw` rồi phân tích JSON tại một nơi. Khi JSON sai, helper gửi `400` với `{"error":"Dữ liệu không hợp lệ"}` và trả `null`; route dừng ngay bằng `if (!body) return` hoặc `if (!payload) return`, tránh xử lý tiếp hoặc gửi phản hồi hai lần.

Giá trị JSON `null` vẫn trở thành `{}` nhờ `JSON.parse(raw) || {}`. Không gộp `null` với JSON sai cú pháp: `{}` tiếp tục đi qua các bước kiểm tra nghiệp vụ của từng route.

| Đường API | Cách gọi helper | Body rỗng hoặc toàn khoảng trắng | JSON sai cú pháp | Body JSON `null` |
|---|---|---|---|---|
| `POST /api/bookings` | `readJsonBody(request, response)` | `400`, `Dữ liệu không hợp lệ` | `400`, `Dữ liệu không hợp lệ` | `400`, `Thông tin chưa hợp lệ` |
| `PATCH` hoặc `POST /api/bookings/:id/cancel` | `readJsonBody(request, response, {allowEmpty: true})` | Dùng `{}`, mặc định hủy một lịch; tiếp tục kiểm tra lịch | `400`, `Dữ liệu không hợp lệ` | Dùng `{}`, mặc định hủy một lịch; tiếp tục kiểm tra lịch |
| `PATCH /api/bookings/:id/reschedule` | `readJsonBody(request, response, {allowEmpty: true})` | Dùng `{}`, kiểm tra giờ trả `400`, `Giờ kết thúc phải sau giờ bắt đầu` | `400`, `Dữ liệu không hợp lệ` | `400`, `Giờ kết thúc phải sau giờ bắt đầu` |

Hủy lịch vẫn có thể trả `404` nếu không tìm thấy lịch hoặc `409` nếu lịch đã bắt đầu/đã qua. `allowEmpty: true` chỉ cho route tiếp tục xử lý body rỗng, không bỏ qua điều kiện nghiệp vụ. Kiểm tra khoảng trắng trong bảng trên dựa vào đối chiếu mã gốc và mã refactor; script capture gốc có trường hợp body rỗng, không có yêu cầu chỉ chứa khoảng trắng.

## 3. Quy trình kiểm chứng thực tế khi nộp lại

Các bằng chứng được tạo mới ngày **30/12/2026, giờ Việt Nam (UTC+07:00)**. Đây là lần chạy lại phục vụ nộp lại, không phải bản ghi được dựng cho phiên nộp cũ. Môi trường: Windows, Node.js `v22.19.0`, npm `11.6.0`, Git `2.47.1.windows.2`.

1. Xuất commit gốc `f3a2032` bằng `git archive` vào một thư mục tạm độc lập. Nguồn và đường dẫn thực tế nằm trong [00-baseline-setup.txt](evidence/00-baseline-setup.txt).
2. Trên bản gốc chưa thay đổi, chạy `npm test`, sau đó `node scripts/capture-responses.js before.txt`.
3. Giao agent `/root/refactor_reader` gom ba đoạn đọc body trong bản gốc đó. Lời giao nguyên văn và kết quả được ghi tại [ai-log.md](ai-log.md).
4. Sau khi agent sửa, chạy `npm test`, `node scripts/capture-responses.js after.txt`, rồi `git diff --no-index before.txt after.txt` tại cùng thư mục.
5. So sánh tệp agent sửa với `server/index.js` của commit `ed69b92` và bản nộp hiện tại: giống nhau sau khi chuẩn hóa xuống dòng CRLF/LF. Toàn bộ tệp gốc khác trong thư mục agent giữ nguyên byte so với bản xuất ban đầu. Test và script capture cũng khớp commit gốc.
6. Đưa hai tệp capture được tạo bởi các lệnh trên về gốc repository nộp bài. Chạy lại test và capture trực tiếp tại `ex06/app`, sau đó so sánh với `before.txt` một lần nữa.
7. Bổ sung tài liệu, nhật ký và evidence bằng commit tài liệu riêng, giữ nguyên commit refactor.

Các lần capture và test API đều dùng server thật với cơ sở dữ liệu SQLite tạm do helper tạo, tránh phụ thuộc dữ liệu cũ giữa hai lượt.

| Bước | Lệnh | Kết quả thực tế | Bằng chứng |
|---|---|---|---|
| Trước refactor | `npm test` | 27 test đạt, 0 lỗi; mã thoát `0` | [01-before-test.txt](evidence/01-before-test.txt) |
| Trước refactor | `node scripts/capture-responses.js before.txt` | Ghi 15 phản hồi; mã thoát `0` | [02-before-capture.txt](evidence/02-before-capture.txt), [before.txt](before.txt) |
| Sau agent refactor | `npm test` | 27 test đạt, 0 lỗi; mã thoát `0` | [03-after-test.txt](evidence/03-after-test.txt) |
| Sau agent refactor | `node scripts/capture-responses.js after.txt` | Ghi 15 phản hồi; mã thoát `0` | [04-after-capture.txt](evidence/04-after-capture.txt), [after.txt](after.txt) |
| So sánh trước/sau | `git diff --no-index before.txt after.txt` | Không có khác biệt; mã thoát `0` | [05-response-diff.txt](evidence/05-response-diff.txt) |
| Kiểm tra phạm vi | So sánh bản xuất, Git blob và SHA-256 | Chỉ server được refactor; test/script gốc giữ nguyên | [06-integrity.txt](evidence/06-integrity.txt) |
| Kiểm tra bản nộp | `npm test` | 27 test đạt, 0 lỗi; mã thoát `0` | [07-final-test.txt](evidence/07-final-test.txt) |
| Kiểm tra bản nộp | `node scripts/capture-responses.js after.txt` | Ghi 15 phản hồi; mã thoát `0` | [08-final-capture.txt](evidence/08-final-capture.txt) |
| Kiểm tra bản nộp | `git diff --no-index before.txt after.txt` | Không có khác biệt; mã thoát `0` | [09-final-diff.txt](evidence/09-final-diff.txt) |

Git trên Windows có in cảnh báo LF sẽ chuyển thành CRLF. Cảnh báo được giữ nguyên trong evidence; phần diff không có thay đổi. Hai tệp capture hiện tại còn được kiểm tra giống nhau từng byte, mỗi tệp **2.369 byte**, cùng SHA-256:

```text
7cb24225cb5f43dad016c0912fa0c462367968ecbe0a29eb7fc5b0a4fd456d0a
```

## 4. Bảng đối chiếu 15 yêu cầu HTTP

Các dòng bên dưới theo đúng thứ tự của script gốc. Cột cuối mô tả nội dung phản hồi ở cả hai lượt; JSON đầy đủ và trạng thái dữ liệu nằm trong hai tệp capture.

| STT | Yêu cầu / body | HTTP trước | HTTP sau | Nội dung đối chiếu — giống nhau |
|---|---|---|---|---|
| 1 | `POST /api/bookings`, dữ liệu hợp lệ | 201 | 201 | `{"ok":true}` |
| 2 | `POST /api/bookings`, lặp lại lịch vừa tạo | 409 | 409 | `Phòng đã có người đặt trong giờ này` |
| 3 | `POST /api/bookings`, body rỗng | 400 | 400 | `Dữ liệu không hợp lệ` |
| 4 | `POST /api/bookings`, `{bad` | 400 | 400 | `Dữ liệu không hợp lệ` |
| 5 | `POST /api/bookings`, `null` | 400 | 400 | `Thông tin chưa hợp lệ` |
| 6 | `PATCH /api/bookings/1/cancel`, body rỗng | 200 | 200 | `status: cancelled`, `cancelledIds: [1]` |
| 7 | `PATCH /api/bookings/2/cancel`, `{bad` | 400 | 400 | `Dữ liệu không hợp lệ` |
| 8 | `PATCH /api/bookings/2/cancel`, `null` | 200 | 200 | `status: cancelled`, `cancelledIds: [2]` |
| 9 | `POST /api/bookings/3/cancel`, body rỗng | 200 | 200 | `status: cancelled`, `cancelledIds: [3]` |
| 10 | `PATCH /api/bookings/4/reschedule`, body rỗng | 400 | 400 | `Giờ kết thúc phải sau giờ bắt đầu` |
| 11 | `PATCH /api/bookings/4/reschedule`, `{bad` | 400 | 400 | `Dữ liệu không hợp lệ` |
| 12 | `PATCH /api/bookings/4/reschedule`, `null` | 400 | 400 | `Giờ kết thúc phải sau giờ bắt đầu` |
| 13 | `PATCH /api/bookings/4/reschedule`, giờ `10:00–11:00` | 200 | 200 | `ok: true`, `id: 4`, `startTime: 10:00`, `endTime: 11:00` |
| 14 | `GET /api/bookings` | 200 | 200 | 4 lịch: 3 lịch `cancelled`, lịch số 4 `booked` với giờ mới |
| 15 | `GET /api/rooms?date=2030-03-04` | 200 | 200 | 3 phòng; phòng 1 bận `10:00–11:00`, hai phòng còn lại trống |

Không phát hiện khác biệt, nên không cần giao agent sửa thêm. Kết quả chứng minh phản hồi của toàn bộ 15 yêu cầu trong kịch bản giữ nguyên; bộ 27 test sẵn có cũng đạt. Đây là phạm vi đã kiểm chứng, không phải khẳng định đã thử mọi đầu vào HTTP có thể có.

## 5. Cách tái hiện từ lịch sử Git

Có thể kiểm tra lại mà không ghi đè bản làm bài. Mở PowerShell tại gốc repository, dùng hai thư mục tạm mới chưa tồn tại:

```powershell
$beforeDir = Join-Path $env:TEMP ('ex06-before-' + [guid]::NewGuid().ToString('N'))
$afterDir = Join-Path $env:TEMP ('ex06-after-' + [guid]::NewGuid().ToString('N'))
git worktree add --detach $beforeDir f3a2032
git worktree add --detach $afterDir ed69b92

Push-Location $beforeDir
npm test
node scripts/capture-responses.js before.txt
Pop-Location

Push-Location $afterDir
npm test
node scripts/capture-responses.js after.txt
Pop-Location

git diff --no-index (Join-Path $beforeDir 'before.txt') (Join-Path $afterDir 'after.txt')
git diff f3a2032 ed69b92 -- tests scripts/capture-responses.js
git show --stat ed69b92
```

Hai lệnh diff phải không in thay đổi. Các lịch seed dùng trong kịch bản capture nằm ở tháng 03/2027; bằng chứng này được tạo ngày 30/12/2026 khi những lịch đó chưa bắt đầu. Chạy lại sau các ngày seed có thể cho phản hồi hủy lịch khác với bằng chứng lưu tại đây vì quy tắc thời gian của ứng dụng.

## 6. Đối chiếu yêu cầu bàn giao

| Yêu cầu | Sản phẩm / bằng chứng |
|---|---|
| Chạy test và capture trước thay đổi | `01-before-test.txt`, `02-before-capture.txt`, `before.txt`, có ghi commit gốc |
| Giao agent tách phần đọc dữ liệu | `ai-log.md`, agent `/root/refactor_reader`, mã được kiểm tra khớp refactor đã nộp |
| Chạy test và capture sau thay đổi | `03-after-test.txt`, `04-after-capture.txt`, `after.txt` |
| So sánh trước/sau, sửa nếu khác | Diff mã `0`; hai tệp giống từng byte, không cần lượt sửa thêm |
| Commit refactor riêng | `ed69b92`, chỉ thay đổi `server/index.js` |
| Không sửa test / thêm chức năng | `06-integrity.txt`, `10-refactor-diff.txt`, `11-scope-and-environment.txt` |
| Mã, tài liệu và các bảng | Mã nguồn, `README.md`, tệp `answers.md` này |
| Nhật ký từ mẫu | `ai-log.md`, được chép từ `templates/ai-log.md` rồi điền |
| Thư mục bằng chứng | `evidence/`, dùng bản chép đầu ra lệnh theo đề |
| Không đưa thông tin bí mật / thư mục cài đặt lên Git | Kiểm tra danh sách tệp commit; không có `.env`, mật khẩu, khóa API hoặc `node_modules` |

Bản nộp để chấm phải là repository GitHub có quyền xem, chứa các tệp trên ngay ở gốc; không nộp file ZIP. Thao tác đồng bộ GitHub và nộp lại trên LMS được hướng dẫn trong `README.md`.
