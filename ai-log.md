# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Refactor lại Bài 06 trong C:/Users/Admin/AppData/Local/Temp/s13-ex06-ph6ccqz2/app, bản gốc f3a2032 đã được xuất và đã chạy npm test (27/27), node scripts/capture-responses.js before.txt. Chỉ sửa server/index.js: gom ba đoạn đọc body thành readJsonBody(request, response, {allowEmpty = false} = {}), dùng allowEmpty: true cho hủy và đổi giờ; giữ nguyên mã HTTP, thông báo, null, body rỗng và khoảng trắng. Giữ phần triển khai tương ứng bản refactor ed69b92 trong repo chính để dễ đối chiếu. Không sửa tests, script capture, giao diện hoặc nghiệp vụ; không commit hay chạy capture/test (tôi sẽ chạy). Trả về tóm tắt thay đổi và điểm cần kiểm. Đọc AGENTS.md tại thư mục đó trước khi sửa. | Agent `/root/refactor_reader` chỉ sửa `server/index.js`: một vòng đọc body trong helper, ba nơi gọi; đặt lịch mặc định không cho rỗng, hủy và đổi giờ cho rỗng; báo khớp `ed69b92` sau chuẩn hóa xuống dòng. Agent không chạy test/capture hoặc commit theo đúng phân công. | Trước giao việc: 27/27 test đạt, capture 15 phản hồi. Sau giao việc: chạy lại được 27/27 test, capture 15 phản hồi và diff mã `0`; kiểm tra toàn bộ tệp gốc khác giữ nguyên; đối chiếu server của agent với bản nộp và commit `ed69b92`. Chạy lại test/capture/diff trực tiếp tại bản nộp cũng đạt. Xem các tệp đánh số `00` đến `11` trong `evidence/` và bảng liên kết tại `answers.md`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Bài nộp trước thiếu `answers.md`, `ai-log.md`, `evidence/`; hai tệp capture có trên máy nhưng chưa được Git theo dõi. Ở lượt refactor lại trong nhật ký này, không phát hiện agent đổi hành vi hoặc sửa ngoài `server/index.js`.
- Phát hiện bằng cách nào: Đối chiếu nhận xét 30/100 của giảng viên do người học cung cấp với danh sách tệp thực tế và `git status`. Với lượt agent mới, so sánh các tệp với bản xuất commit `f3a2032`, so sánh server với `ed69b92`, chạy bộ test gốc và diff toàn bộ phản hồi.
- Đã xử lý và kiểm lại ra sao: Khôi phục nguồn kiểm chứng bằng cách xuất commit trước refactor vào thư mục tạm; chạy before trước khi giao agent, rồi chạy after sau khi agent sửa. Bổ sung đầy đủ tài liệu, các bảng, nhật ký theo mẫu, bản chép đầu ra lệnh và hai tệp capture vào thư mục nộp bài. Kết quả 27 test đạt, 15 phản hồi giống từng byte; test và script capture gốc giữ nguyên. Commit tài liệu riêng, không viết lại lịch sử Git của bài cũ.

## 3. Nguồn mẫu và phạm vi nhật ký

Tệp này được chép trực tiếp từ `templates/ai-log.md` trong gói tài nguyên rồi điền, giữ hai mục của mẫu. Nhật ký ghi lượt giao agent thực tế phục vụ nộp lại ngày **30/12/2026 (UTC+07:00)**. Không suy đoán lời giao hoặc đầu ra lệnh của lần nộp cũ.

Phản hồi chính của agent: “Đã refactor duy nhất `server/index.js` trong thư mục kiểm chứng”; agent nhắc cần chạy kiểm chứng sau refactor. Việc chạy lệnh, lưu bằng chứng, so sánh và hoàn thiện hồ sơ do agent chính thực hiện sau khi nhận bàn giao. Vì before/after giống nhau, không có lượt giao sửa thứ hai.
