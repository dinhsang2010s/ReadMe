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
---------------------------------------
Hãy thêm vào Web API C# này hệ thống tự init dữ liệu lần đầu và quét lại theo chu kỳ cho 4 store MongoDB: filemetadata_store, category_store, codename_store, client_store.

RÀNG BUỘC CAO NHẤT: backend dashboard hiện có (filter theo range time) phải hoạt động y như cũ. Không sửa controller, service, query, model, response của dashboard. Nếu bắt buộc phải sửa, DỪNG và hỏi tôi.

## 1. SCHEMA (là hợp đồng: đúng tên field, hoa/thường, kiểu dữ liệu, cấu trúc _id)
### Nguồn MongoDB: filemetadata (khoảng 18.000.000 document, chỉ đọc)
_id: string, name: string, clientID: number, size: number, type: number (0|1), createdAt: Date, updatedAt: Date, disabled: bool

### Đích: filemetadata_store
<<dán interface>>
- Mỗi document đại diện cho: <<một client | một client theo ngày | một client theo tháng>>
- Mốc thời gian lấy từ: <<createdAt | updatedAt>>, múi giờ: Asia/Ho_Chi_Minh

### Đích: category_store
<<dán interface>>
- Bảng SQL nguồn: <<tên bảng>>

### Đích: codename_store
<<dán interface>>
- Bảng SQL nguồn: <<tên bảng>>

### Đích: client_store (có ClientID, CategoryID, CodeNameID)
<<dán interface>>
- Bảng SQL nguồn: <<tên bảng>>

## 2. KHẢO SÁT TRƯỚC, CHƯA SỬA CODE
- Dashboard đang đọc collection nào, field nào, filter range time trên field nào
- Schema ở mục 1 có khớp với code dashboard và dữ liệu thật không
- Có code nào khác đang ghi vào 4 store không ($inc, job, event...)
- Cách đăng ký MongoDB, SQL Server, background job, phân quyền, test
- Index đang có trên 4 store và filemetadata
- Kế hoạch: file thêm mới, file phải sửa, bảng mapping nguồn → đích của từng field, rủi ro
DỪNG chờ tôi duyệt. Phải hỏi tôi nếu: schema không khớp, có field không tính được từ nguồn, store không có mốc thời gian mà dashboard cần filter theo thời gian, hoặc có code khác đang ghi vào store.

## 3. INIT filemetadata_store
- MỘT aggregation chạy trong MongoDB: $match { disabled: false, size: { $gt: 0 } } → $group → $project đúng schema đích → $out
- Khóa $group theo đúng đơn vị ở mục 1. Nếu theo ngày/tháng, dùng $dateTrunc với timezone Asia/Ho_Chi_Minh
- Tổng size gồm cả type 0 và 1; đếm riêng type = 1 và type = 0; các tổng dùng kiểu long
- allowDiskUse = true, maxTimeMS theo cấu hình
- KHÔNG load document về C#, KHÔNG lặp query theo client
- Không có document khớp $match: báo lỗi, giữ nguyên store

## 4. ĐỒNG BỘ category_store, codename_store, client_store
- Đọc SQL Server bằng cách project đang dùng, chỉ đọc, lọc disabled = 0, chỉ lấy cột có trong schema
- Đọc xong cả 3 bảng rồi mới ghi. Bảng nào lỗi hoặc trả 0 dòng: giữ nguyên cả 3 store
- Ghi bằng bulkWrite upsert theo khóa của schema; thành công mới xóa dòng không còn trong kết quả SQL
- Log Warning số client có CategoryID/CodeNameID không tồn tại trong store tương ứng

## 5. CẤU HÌNH appsettings.json
"StoreInit": {
  "Enabled": false,
  "TargetSuffix": "_shadow",
  "CheckEverySeconds": 60,
  "FileMetadata": { "IntervalMinutes": 360, "MaxRunMinutes": 30, "RetryDelayMinutes": 10 },
  "Reference": { "IntervalMinutes": 60, "MaxRunMinutes": 5, "RetryDelayMinutes": 5 }
}
- Enabled = false: hệ thống chạy y như trước khi thêm tính năng
- TargetSuffix = "_shadow": ghi vào filemetadata_store_shadow, ... để so sánh; "" là ghi vào store thật
- Validate cấu hình khi khởi động nếu Enabled = true

## 6. LỊCH CHẠY, KHÓA, LỊCH SỬ
- Hai job độc lập: FileMetadata (mục 3) và Reference (mục 4). Job này lỗi không ảnh hưởng job kia
- Dùng scheduler sẵn có; nếu không có thì dùng BackgroundService. Lỗi của job không được làm sập Web API
- Chưa từng chạy thành công → init lần đầu. Đã qua IntervalMinutes kể từ lúc BẮT ĐẦU lần thành công gần nhất → chạy lại. Lỗi → chờ RetryDelayMinutes
- Lịch sử lưu trong MongoDB theo job + collection đích, restart app không làm chạy thừa: trạng thái, startedAt, elapsedMs, số document, lỗi
- Mỗi job một khóa atomic trong MongoDB, có ownerId, hết hạn sau MaxRunMinutes + 5 phút. Lấy được khóa phải kiểm tra lại điều kiện đến hạn
- Store thật đã có dữ liệu mà chưa có lịch sử: KHÔNG ghi đè, chờ admin gọi init với overwrite=true

## 7. API QUẢN TRỊ (route mới, chỉ admin)
- POST /api/store-init/{filemetadata|reference}?overwrite=false → 202, hoặc 409 nếu đang chạy hoặc cần overwrite
- GET /api/store-init/status → lần chạy gần nhất và lần kế tiếp của từng job

## 8. TÍCH HỢP
- Code mới nằm trong thư mục riêng, đăng ký bằng AddStoreInit(configuration); chỉ thêm tối thiểu vào Program.cs/Startup.cs và appsettings.json
- Dùng lại kết nối MongoDB và SQL Server sẵn có, theo style của project
- Không refactor, không nâng cấp package, không đổi serializer/convention toàn cục của MongoDB

## 9. TEST
- Toàn bộ test cũ pass, không sửa test cũ
- Tính đúng số liệu; bỏ qua disabled và size = 0; đúng ở ranh giới ngày/tháng theo giờ Việt Nam; tổng vượt int32
- Lần đầu, chưa đến hạn, đến hạn, restart, hai instance cùng lúc, lỗi giữa chừng
- Document sinh ra đọc được bằng chính model của dashboard
- Response dashboard trước và sau khi thêm tính năng giống hệt nhau khi Enabled = false

## 10. ĐỐI CHIẾU TRƯỚC KHI GHI THẬT
1. Chạy trên local với "_shadow"
2. Tổng số file trong shadow bằng countDocuments của nguồn với cùng điều kiện lọc
3. Nếu store thật đã có dữ liệu: so sánh với shadow, báo cáo số dòng khớp, lệch, thiếu, thừa, kèm 10 ví dụ lệch
4. Chạy query range time của dashboard trên shadow với ít nhất 3 khoảng thời gian, so với kết quả tính trực tiếp từ filemetadata
DỪNG và báo cáo. Tôi sẽ tự quyết định khi nào đổi TargetSuffix thành "".

## 11. AN TOÀN
- Chỉ chạy trên local, không kết nối staging/production
- Không sửa, xóa dữ liệu trong filemetadata và SQL Server
- Không tự tạo index hoặc migration, chỉ đề xuất kèm lý do
- Không ghi connection string, mật khẩu vào code, log, báo cáo
- Không bịa số liệu; việc chưa kiểm chứng phải ghi rõ
