# eHealthCare — Bàn giao quản trị nền và kiểm thử

Nhánh `feat/admin-tv4` đã ghép `main` tại `dfb428c`. Phạm vi theo *Chia việc baby.docx*. Các quy tắc, giao diện và số liệu được đối chiếu với *BaoCao_Test4.docx*, mục 1.1.4, 1.2.4, 2.3.4, Hình 3.25–3.29 và Flowchart 6.

| Chức năng | Nơi mở sau khi đăng nhập admin | Phần TV4 bàn giao |
|---|---|---|
| UC03, M10a | `/admin/doctors` | Tìm theo mã hoặc tên, lọc khoa và trạng thái. Bảng ca theo ngày và phòng. Kiểm tra E5b, E5c, E5d và 5a khi phân công hoặc đổi lịch. |
| UC03, M10b | Nút Thêm bác sĩ hoặc Sửa | Hồ sơ, phòng mặc định, tạm nghỉ, làm việc lại. Tạo bác sĩ không tự cấp tài khoản đăng nhập. |
| UC04, M11a | `/admin/catalog` | Chuyên khoa, giá khám, ngừng và mở lại. |
| UC04, M11b | `/admin/catalog/medicines` | Tồn ban đầu, nhập thêm, lọc theo tồn, cảnh báo 0 và 1–20, ngừng dùng và mở lại. |
| UC05, M12 | `/admin/config` | Thêm, đổi tên, đổi giờ và ngừng ca. Cấu hình bảo hiểm, khóa KBH. Lưu cả hai bảng và nhật ký trong một giao dịch. |

## Ghép vào dự án của nhóm

Từ thư mục gốc bản sao Git sạch, đặt file `TV4.patch` ở thư mục cha. Nếu đã có nhánh cá nhân, chuyển sang nhánh đó và bỏ qua lệnh tạo nhánh. Dùng một trong hai cách nhận code, áp dụng patch hoặc mở bản nguồn đầy đủ trong ZIP.

```bash
git switch -c feat/admin-tv4 main
git apply --check ../TV4.patch
git apply --index ../TV4.patch
git diff --cached --stat
```

Nếu dự án còn nguyên bản TV4 cũ ở `9c4d931`, dùng riêng `Tu-TV4-cu.patch` với hai lệnh `git apply` tương ứng. Bản cập nhật này bao gồm các thay đổi của nhóm ở `dfb428c`. Nếu nhóm đã sửa các tệp liên quan, chạy bước kiểm tra trước và ghép theo từng thay đổi. Không áp dụng cả hai patch.

Hai tệp dùng chung cần để ý là `templates/layout/base.html` (header, sidebar và CSS) và `config/DataInitializer.java` (gọi BCrypt riêng cho từng tài khoản mới theo NFR01). Patch từ `dfb428c` giữ nguyên SecurityConfig, AuthController, POM, entity, repository và V1–V3. Thống nhất số phiên bản Flyway V4, V5 với nhóm trước khi chạy lần đầu trên máy chung. Tránh đổi tên, nội dung migration đã thực thi.

### Khởi chạy

1. Cài JDK 21 và SQL Server 2022 hoặc mới hơn. Tạo **CSDL chỉ dành cho demo** bằng `CREATE DATABASE eHealthCareDemo`. Đặt cùng múi giờ Việt Nam cho JVM và SQL Server.
2. Sao chép `src/main/resources/application-local.properties.example` thành `application-local.properties` cùng thư mục. Đổi `databaseName` thành `eHealthCareDemo`, điền thông tin đăng nhập SQL có quyền chạy Flyway trong DB này. Không đưa tệp cá nhân vào Git.
3. Chạy `.\mvnw.cmd spring-boot:run` trong PowerShell hoặc `bash mvnw spring-boot:run` trên Linux/macOS. Nếu dùng JAR đã đóng gói, đặt bản cấu hình `application-local.properties` cạnh JAR rồi chạy `java -jar ehealthcare-tv4.jar` từ thư mục đó.
4. Mở [trang đăng nhập](http://localhost:8080/login), dùng `admin` và mật khẩu mẫu `123456`. Sau khi vào M09a, chọn **Bác sĩ & ca trực**. M09a trên nhánh gốc mới là trang tạm. M13 bật khi controller của TV3 đăng ký `/admin/statistics`.

Chỉ dùng các tài khoản và thông tin bệnh nhân giả trên môi trường thử riêng. Bản JAR này gồm khung lõi và TV4. Nhóm cần đóng gói lại sau khi ghép các phân hệ khác.

### Dữ liệu và reset

V2 trong kho chỉ có `SELECT 1` nhưng đã thuộc lịch sử Flyway. **Giữ nguyên checksum V1–V3**. `V4__seed_demo.sql` thực hiện phần nạp dữ liệu được giao dưới tên V2. Một bản SQL mang tên V2 được để riêng ngoài dự án cho mục đích nộp theo phân công. Không chép nó vào thư mục migration hiện tại.

V5 áp dụng QĐ1 và giờ ca Hình 3.29 trên dữ liệu mẫu. V5 giữ nguyên V4 đã phát hành. Tệp V2 để nộp riêng gộp hai bước trên, chỉ dùng sau V1 trong CSDL riêng. Nếu dùng sqlcmd để thử tệp đó với V1, bật `-I` cho QUOTED_IDENTIFIER.

V4 tự nạp khi CSDL rỗng hoặc chỉ có các tài khoản đúng mẫu của khung lõi. Tài khoản cũ giữ mật khẩu đã lưu. V4 bỏ qua dữ liệu mẫu khi phát hiện dữ liệu khác. Muốn chạy bộ kiểm thử, dùng DB demo mới. Thời điểm tạo lịch lấy từ GETDATE(), gồm ca Khuya hôm qua và năm ca của hôm nay, ngày mai. Nếu đổi ngày diễn tập, tạo lịch mới trên M10a hoặc reset bản thử.

Khi nâng cấp từ V4, V5 chỉ sửa gói demo còn đúng giá trị mẫu cũ và chưa có log sửa gói. Bước chuyển giờ tự động chỉ áp dụng cho bộ 5 ca, 11 lịch mẫu đúng ngày, đúng giờ cũ, chưa có lượt và chưa có log ca. Nếu DB đã vận hành, đối chiếu M12 với bảng dưới, đổi từng ca khi rảnh hoặc tạo DB demo mới để trình bày. Các tài khoản cũ giữ nguyên mật khẩu và salt. Nếu bản lõi cũ từng dùng chung một salt, cần đổi mật khẩu riêng từng tài khoản hoặc dùng DB thử mới để kiểm tra NFR01.

**Reset sẽ xóa toàn bộ dữ liệu nghiệp vụ, nhật ký và tài khoản trong DB được xác nhận.** Dừng ứng dụng, sao lưu dữ liệu cần giữ, chọn đúng DB demo trong SSMS. Mở `scripts/reset_demo.sql`, thay duy nhất dòng `DECLARE @confirmDatabase sysname = NULL;` bằng `DECLARE @confirmDatabase sysname = N'eHealthCareDemo';` nếu đó là đúng tên DB. Chạy cả file. Script kiểm tra tên và dấu `EHC_Demo`, xóa theo thứ tự khóa ngoại rồi gọi lại `dbo.usp_SeedEhcDemo` và `dbo.usp_ApplyEhcDemoDefaults` trong một giao dịch. Lịch sử Flyway được giữ nguyên. Các số IDENTITY có thể tăng sau reset. Không dùng số ID cố định khi tra lịch. Kiểm tra kết quả 11 lịch, 6 bệnh nhân, 0 lượt và thời gian dưới 5.000 ms trên máy trình diễn.

## Quy tắc đã chốt theo báo cáo

- **FR11 và FR12**. M10b bắt buộc mã, họ tên, trình độ, khoa, phòng và SĐT. Báo cáo liệt kê 5 dấu sao ở FR11 và yêu cầu liên kết khoa ở FR12. Phân công yêu cầu đủ 6 ô. Email nội bộ và ghi chú chuyên môn là tùy chọn. SĐT mẫu có 10 chữ số bắt đầu bằng 0, mã phòng nhận cả dạng P.201. Đổi trạng thái qua biểu mẫu hay nút trên bảng đều phải xử lý lịch chưa kết thúc trước khi tạm nghỉ.
- **FR13–15 và BR07**. Mặc định Sáng 07:00–11:00, Trưa 11:00–14:00, Chiều 14:00–17:30, Tối 17:30–21:00, Khuya 21:00–07:00 hôm sau. Tại 07:00 ca Sáng bắt đầu. M12 giữ tối thiểu một ca, cho phép khoảng nghỉ và kiểm tra trùng giờ trên toàn bộ bản nháp kể cả qua đêm. Có thể dịch ranh giới hai ca trong một lần lưu.
- **UC05**. Khôi phục mặc định điền cả hai bảng vào bản nháp. Hủy thay đổi tải lại cấu hình đã lưu. Khi lưu, máy chủ kiểm tra phiên bản và khóa các dòng cấu hình. Ca đang chạy hoặc còn lượt chờ, đang khám được bảo vệ. Xóa ca là ngừng áp dụng, phải đổi hết lịch tương lai trước. Đổi giờ ca đã có lịch sẽ tạo mã mới, giữ mã cũ cho lịch sử và chỉ chuyển lịch tương lai chưa có lượt sau khi xác nhận. Dữ liệu và log cùng hoàn tác nếu một bước thất bại.
- **FR36**. Tồn ban đầu là số nguyên không âm. Khi sửa giá phải giữ nguyên tồn. Nhập thêm yêu cầu số nguyên dương. Thuốc đang dùng hết hàng khi tồn 0, sắp hết khi tồn 1–20. Thuốc ngừng sử dụng có bộ lọc riêng.
- **QĐ1, BR11–15 và NFR05**. TV4 cung cấp tham số. TV3 tính tiền cho từng hóa đơn. Tổng phí T bằng tiền khám cộng tiền thuốc. Lấy số nhỏ nhất giữa T, T nhân tỷ lệ và trần. Làm tròn một lần đến đồng với 0,5 làm tròn lên, sau đó trừ khỏi T. Phí tháng không cộng vào T. Hóa đơn đã thu dùng dữ liệu đã chụp.

| Gói | Phí tháng | Tỷ lệ | Trần mỗi lần khám | Ví dụ |
|---|---:|---:|---:|---|
| BH1 | 100.000 đ | 50% | 500.000 đ | T bằng 2.000.000 đ, thu 1.500.000 đ |
| BH2 | 300.000 đ | 80% | 1.000.000 đ | T bằng 1.000.000 đ, thu 200.000 đ |
| KBH | 0 đ | 0% | 0 đ | Thu toàn bộ T, khóa cả ba ô và chặn ghi trên máy chủ |

## Điểm nối giữa các nhánh

- **Lõi** giữ phân quyền `/admin/**` cho ADMIN và CSRF. Layout mới ở `templates/layout/layout-staff.html`. Dùng `layout:decorate="~{layout/layout-staff}"`, `layout:fragment="content"`, truyền `pageTitle` và `activeMenu`. Trang cũ dùng `layout/base` với `showSidebar=true` cũng thấy sidebar 200 px và thẻ ca.
- **TV1** phụ trách M09a/b và Kiosk. Dùng menu `patients`, thay đúng route tạm trong `AuthController`. Lọc ca Đang áp dụng, bác sĩ Đang làm việc và khoa Đang sử dụng. Khi đăng ký phải kiểm tra lại lịch, thời điểm và trạng thái trên máy chủ trước lúc gọi `sp_CapSoThuTu`. Khóa lịch hoặc đọc lại dưới khóa ngay trong giao dịch đăng ký để tránh dùng màn hình Kiosk đã cũ.
- **TV2** lấy BS001 qua NV002. Lịch và hàng đợi dùng `MaLichTruc`. Ca Khuya sau 0 giờ thuộc ngày bắt đầu. Lớp `DutyTimes` chỉ phục vụ TV4, tránh trùng tên với `ShiftUtils`. Khi hàm chung sẵn sàng, đối chiếu kiểm thử tại 0 giờ và đúng giờ kết thúc. Giá khám và giá thuốc được chụp vào phiếu, đơn. Thuốc ngừng dùng không được kê mới.
- **TV3** phụ trách M13, menu `statistics`, và dịch vụ log chung. Dùng một bean triển khai `com.ehealthcare.ehealthcare.service.admin.AdminAudit` hoặc adapter gọi `AuditLogService` của TV3. Chữ ký là `void log(String employeeId, String action, String objectType, String objectId, String oldJson, String newJson)`. Dùng giao dịch hiện tại, truyền thẳng JSON, không mã hóa JSON lần hai, không nuốt lỗi, không dùng REQUIRES_NEW. Spring ưu tiên bean chính thay cho `JpaAdminAudit` có `@Fallback`. Nếu chưa có adapter, bản này vẫn ghi một lần vào `NhatKyHeThong` bằng JPA.
- **BR20** áp dụng cho TV4 ở UC04 và UC05. Dùng `AppConstants`, mã nhân viên lấy từ phiên đăng nhập, không lấy từ form. Giá trị cũ có thể NULL khi thêm mới. Đổi giờ ghi mã ca gốc ở MaDoiTuong, mã mới và các lịch đã chuyển trong GiaTriMoi. Không thêm log UC03 vì V1 chưa cho phép đối tượng BacSi hay LichTruc. Hai thủ tục UC15 trong V3 đã tự ghi chuỗi trạng thái dạng văn bản. TV3 và nhóm lõi cần thống nhất ghi một lần và chuẩn hóa JSON bằng migration mới theo phân công BR20. Không sửa V3 đã chạy.

### Đồng bộ lịch cho M03 và M05a

`ScheduleStore.currentDuties()` trả các dòng `CurrentDuty` có mã lịch, ngày bắt đầu, ca, bác sĩ, họ tên, trình độ, khoa và phòng. Đã loại ca ngừng, bác sĩ nghỉ và khoa ngừng. TV1 lọc theo khoa được chọn, TV2 lọc theo bác sĩ của phiên đăng nhập. Khi chuyển ca, đọc lại lịch theo giờ máy chủ. Không gửi nguyên entity bác sĩ ra Kiosk.

Sau khi lưu hồ sơ, lịch, khoa hoặc ca thành công, `GET /kiosk/schedule-version` trả mã phiên bản mới. Phản hồi chỉ chứa một UUID. Màn hình của TV1 và TV2 có thể nạp `/js/schedule-watch.js` và gọi đoạn sau trong mã của trang. Thay `taiLaiDanhSachTruc` bằng hàm tải lịch đang dùng trên màn hình. Hàm này cần trả Promise và giữ nguyên nội dung phiếu đang soạn.

```js
const dungTheoDoi = watchDutySchedule(taiLaiDanhSachTruc);
window.addEventListener('pagehide', dungTheoDoi, {once: true});
```

Hàm tải chạy lần đầu và khi mã đổi, kiểm tra mỗi giây. Cách này dành cho mô hình một máy chủ LAN. Tín hiệu lịch tách riêng khỏi WebSocket STT. Mục tiêu UC03 là đồng bộ màn hình trong 3 giây, cần đo trên bản ghép của nhóm. Nếu đã có cơ chế cập nhật ở M03 hoặc M05a, chỉ giữ một cách tải lại.

## Kiểm thử

Dùng DB thử vừa nạp mẫu, không có thao tác của người khác. Bộ kiểm thử tích hợp sử dụng các mã và lịch tương đối của ngày nạp dữ liệu. Biến môi trường chỉ bật các bài kiểm thử cần bộ mẫu. Các test tự hoàn tác hoặc kiểm chứng giao dịch thất bại.

```powershell
$env:TV4_DEMO_TESTS = "true"
.\mvnw.cmd clean package
```

```bash
TV4_DEMO_TESTS=true bash mvnw clean package
```

Xem `target/surefire-reports`. Ca kiểm tra lỗi khóa ngoại nhật ký cố ý dùng mã nhân viên không tồn tại và phải thấy dữ liệu trước, sau giống nhau. Nếu không bật biến môi trường, Maven sẽ bỏ qua các bài tích hợp TV4. File Excel trong `docs` dành cho kiểm thử liên phân hệ. Chạy nhóm A rồi B liên tiếp sau reset. Từng trường hợp C có điều kiện riêng. Nhập kết quả và mã lỗi ở hai cột cuối. Chỉ đánh Đạt sau khi đã chạy trên bản ghép.

### Đối chiếu khi trình diễn

Mở `scripts/check_tv4.sql` trong SSMS để đọc các phiên bản ca, giờ trùng, ví dụ BH, hóa đơn lệch, số tiền thực thu và log của TV4. Truy vấn chỉ đọc, dùng SQL Server 2022. Trước A09 và B03, chạy trên DB demo mới để 5 dòng tiền mẫu đều khớp. Sau A và B, đối chiếu 2 lượt, tiền khám 240.000 đ, thuốc 1.501 đ, bảo hiểm 60.751 đ và thực thu 180.750 đ.

Bảng Excel có 65 tình huống và 49 dòng đối chiếu đủ UC01–17, BR01–20, NFR01–12. Các ô kết quả để **Chưa chạy** cho đợt kiểm thử trên bản ghép. Riêng C32 cần phối hợp TV3 xử lý hai thủ tục UC15 của V3. C37 cần màn hình của TV1, TV2. C46 và C47 cần thiết bị và bản sao lưu để thử khôi phục trong môi trường riêng.

Kết quả thử trên nhánh TV4 được ghi trong [kịch bản trình bày](Trinh-bay-TV4.md). Chỉ dùng dữ liệu giả để trình diễn.
