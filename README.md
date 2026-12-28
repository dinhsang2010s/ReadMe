Hãy thêm vào Web API C# hiện có trong project này một service tổng hợp collection filemetadata thành filemetadata_store phục vụ dashboard. Service tự init lần đầu, sau đó tự chạy lại theo chu kỳ cấu hình trong appsettings.json. Tích hợp vào Web API gốc, KHÔNG tạo ứng dụng riêng.

## 1. KHẢO SÁT TRƯỚC, CHƯA SỬA CODE
Báo cáo ngắn gọn:
- Phiên bản .NET, MongoDB.Driver, MongoDB server
- Kiến trúc, cách đăng ký MongoDB, background job, phân quyền, logging, test đang dùng
- Tên field THẬT và kiểu BSON của filemetadata (phân biệt hoa/thường), đối chiếu với schema ở mục 2
- filemetadata_store đã có dữ liệu hoặc đang được dùng ở đâu chưa
- Kế hoạch: file sẽ thêm/sửa, điểm khác với yêu cầu, câu hỏi cần trả lời
Sau đó DỪNG, chờ tôi duyệt.

## 2. DỮ LIỆU
Nguồn filemetadata, khoảng 18.000.000 document:
- _id: string (hex của ObjectId), name: string, clientID: number, size: number (byte), type: number (0|1), createdAt: Date, updatedAt: Date, disabled: bool
Đích filemetadata_store, mỗi client một document:
- _id: clientID
- totalSize: long, tổng size của cả type 0 và 1
- totalFile: long, số file type = 1
- totalFileOther: long, số file type = 0
- updatedAt: Date
Nếu schema thật khác, làm theo schema thật và báo tôi trong kế hoạch.

## 3. CẤU HÌNH appsettings.json
"FileMetadataStats": {
  "Enabled": true,
  "SourceCollection": "filemetadata",
  "TargetCollection": "filemetadata_store",
  "IntervalMinutes": 360,
  "CheckEverySeconds": 60,
  "MaxRunMinutes": 30,
  "RetryDelayMinutes": 10,
  "SlowRunWarningMinutes": 15
}
- Dùng Options pattern, validate khi khởi động: tên collection không rỗng, nguồn khác đích, các số > 0
- Dùng lại kết nối MongoDB sẵn có, không thêm connection string mới
- Enabled = false thì không tự chạy, nhưng API init thủ công vẫn dùng được

## 4. LOGIC TỔNG HỢP
- MỘT aggregation chạy hoàn toàn trong MongoDB:
  1. $match { disabled: false, size: { $gt: 0 } }
  2. $group theo $clientID, tính 3 chỉ số
  3. $set updatedAt = $$NOW
  4. $out vào collection đích
- allowDiskUse = true, maxTimeMS lấy từ MaxRunMinutes
- KHÔNG load document về C#, KHÔNG lặp query theo từng client, KHÔNG chia batch
- Trước khi chạy, kiểm tra có ít nhất 1 document khớp $match. Nếu không có thì báo lỗi và dừng, vì $out sẽ thay collection đích bằng kết quả rỗng

## 5. LỊCH CHẠY
- Dùng scheduler sẵn có của project (Hangfire, Quartz...); nếu không có thì dùng BackgroundService + PeriodicTimer
- Mỗi CheckEverySeconds kiểm tra đã đến hạn chưa, dựa vào lịch sử lưu trong MongoDB, không dựa vào biến trong RAM:
  - Chưa từng chạy thành công → chạy init lần đầu
  - Đã qua IntervalMinutes kể từ lúc BẮT ĐẦU lần thành công gần nhất → chạy lại
  - Lần gần nhất lỗi → chờ RetryDelayMinutes rồi thử lại
- Restart app không được làm chạy lại khi chưa đến hạn
- Nếu chưa có lịch sử nhưng collection đích đã có dữ liệu: KHÔNG tự ghi đè, ghi log Warning và chờ admin gọi init với overwrite=true
- Job chạy nền, không làm chậm quá trình khởi động; lỗi của job không được làm sập Web API

## 6. KHÓA VÀ LỊCH SỬ
- Job định kỳ và init thủ công dùng chung một khóa trong MongoDB, lấy khóa bằng thao tác atomic, đúng cả khi có nhiều instance
- Khóa có ownerId và hết hạn sau MaxRunMinutes + 5 phút; chỉ owner được mở khóa
- Sau khi lấy được khóa, job định kỳ phải kiểm tra LẠI điều kiện đến hạn, tránh hai instance chạy nối tiếp nhau
- Lưu lịch sử mỗi lần chạy: trigger (initial|scheduled|manual), status (running|done|failed), startedAt, finishedAt, elapsedMs, số client, tổng file, lỗi
- Bản ghi running có khóa đã hết hạn thì chuyển thành failed

## 7. API
- POST /api/filemetadata-stats/init?overwrite=false → 202; trả 409 nếu đang chạy, hoặc nếu đích có dữ liệu mà overwrite=false
- GET /api/filemetadata-stats/status → lần chạy gần nhất và thời điểm chạy kế tiếp
- GET /api/filemetadata-stats/{clientId} → số liệu kèm updatedAt, 404 nếu không có
- Init và status chỉ dành cho admin; endpoint theo client phải kiểm tra quyền xem client đó, theo cơ chế sẵn có của project
- Đổi route nếu project có quy ước khác

## 8. TÍCH HỢP
- Gom phần đăng ký vào extension method AddFileMetadataStats(configuration), Program.cs/Startup.cs chỉ thêm tối thiểu
- Theo đúng kiến trúc, cách đặt tên và style hiện có
- Không refactor code không liên quan, không thêm package nếu không cần

## 9. TEST (database test riêng, dữ liệu nhỏ)
- Tính đúng 3 chỉ số; bỏ qua disabled = true và size = 0; tổng vượt int32 vẫn đúng
- Chưa có lịch sử → tự init; chưa đến hạn → không chạy; đến hạn → chạy lại; restart → không chạy thừa
- Hai instance cùng lúc → chỉ một lần chạy
- Không có document khớp hoặc aggregation lỗi → collection đích giữ nguyên
- Đích có dữ liệu mà chưa có lịch sử → không tự ghi đè
- Dùng TimeProvider hoặc cách tương đương để test lịch, không chờ thời gian thật

## 10. AN TOÀN
- Chỉ chạy trên local, không kết nối staging/production dù thấy connection string trong config
- Không sửa, xóa document trong filemetadata
- Không tự tạo index trên filemetadata; nếu cần thì đề xuất kèm lý do và chi phí. Gợi ý: { disabled: 1, clientID: 1, type: 1, size: 1 }
- Không ghi connection string hoặc mật khẩu vào code, log, báo cáo

## 11. HOÀN THÀNH KHI
- Build thành công, toàn bộ test cũ và mới đều pass
- Chạy trên local: init lần đầu tự chạy; đổi IntervalMinutes = 2 để xác nhận chạy định kỳ, rồi trả về 360
- Tổng totalFile + totalFileOther bằng countDocuments({ disabled: false, size: { $gt: 0 } }). Nếu lệch, kiểm tra giá trị type khác 0 và 1
- Báo cáo: file đã thêm/sửa, cách cấu hình, cách gọi API, thời gian chạy thực tế, việc chưa kiểm chứng
- Không bịa số liệu; bước nào không chạy được thì ghi rõ lý do
