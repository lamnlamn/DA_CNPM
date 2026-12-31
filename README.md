# DA_CNPM · eHealthCare · Thành viên 4

Phần quản trị phòng khám và kiểm thử của đồ án Công nghệ phần mềm. Bản này gồm khung [eHealthCare của nhóm](https://github.com/pmk0327836248-maker/ehealthcare) tại `dfb428c` và phần TV4 tại `96df367`, đã đối chiếu với báo cáo Test4.

| Màn hình | Đường dẫn | Chức năng |
|---|---|---|
| M10a, M10b · UC03 | `/admin/doctors` | Quản lý bác sĩ, xếp lịch theo phòng, kiểm tra trùng lịch |
| M11a · UC04 | `/admin/catalog` | Quản lý chuyên khoa và giá khám |
| M11b · UC04 | `/admin/catalog/medicines` | Quản lý thuốc, nhập kho, cảnh báo tồn |
| M12 · UC05 | `/admin/config` | Cấu hình ca trực, bảo hiểm và bảo toàn lịch sử |

## Chạy thử

1. Cài JDK 21 và SQL Server 2022. Tạo cơ sở dữ liệu thử riêng bằng lệnh `CREATE DATABASE eHealthCareDemo`.
2. Trong `src/main/resources`, sao chép `application-local.properties.example` thành `application-local.properties`. Điền thông tin kết nối, đặt `databaseName=eHealthCareDemo`. Giữ file này trên máy cá nhân.
3. Từ thư mục gốc, chạy `.\mvnw.cmd spring-boot:run` trên Windows hoặc `bash mvnw spring-boot:run` trên Linux/macOS. Flyway tự tạo bảng và nạp mẫu trên cơ sở dữ liệu trống.
4. Mở [trang đăng nhập](http://localhost:8080/login) bằng tài khoản demo `admin` với mật khẩu `123456`. Chọn **Bác sĩ & ca trực** ở menu bên trái.

Chỉ dùng dữ liệu giả trong môi trường thử. **Script reset xóa dữ liệu nghiệp vụ, nhật ký và tài khoản của cơ sở dữ liệu đã xác nhận.** Đọc [hướng dẫn bàn giao](docs/TV4.md) trước khi sử dụng.

## Nhật ký hệ thống và tích hợp

UC04 và UC05 ghi người thực hiện, thời điểm, đối tượng và dữ liệu cũ/mới dạng JSON trong cùng giao dịch. [AdminAudit](src/main/java/com/ehealthcare/ehealthcare/service/admin/AdminAudit.java) có triển khai JPA dự phòng để chạy độc lập. Khi ghép với TV3, kết nối dịch vụ chung qua interface này và kiểm tra tránh ghi kép. Dùng [truy vấn chỉ đọc](scripts/check_tv4.sql) trong SSMS để đối chiếu.

TV1 và TV2 có thể dùng `ScheduleStore.currentDuties()` và `schedule-watch.js` để đọc lại lịch. Việc đồng bộ trên Kiosk, phòng khám và kiểm thử liên phân hệ cần bản ghép của nhóm.

## Kiểm thử và trình bày

Trên cơ sở dữ liệu thử vừa nạp mẫu, chạy `TV4_DEMO_TESTS=true bash mvnw package`. Với PowerShell, đặt `$env:TV4_DEMO_TESTS = "true"` rồi chạy `.\mvnw.cmd package`.

Bản TV4 đã đạt 40 bài kiểm thử tự động trên JDK 21 và SQL Server 2022. [Bộ 65 tình huống tuần 4](docs/Kiem-thu-tuan-4.xlsx) dành cho kiểm thử toàn nhóm sau tích hợp.

- [Kịch bản trình bày, tài khoản và thẻ mẫu](docs/Trinh-bay-TV4.md)
- [Quy tắc nghiệp vụ và cách ghép với các thành viên](docs/TV4.md)
- [README gốc của nhóm](docs/README-goc.md)

Bản nguồn đã có sẵn trong repo. Các bản vá được nhắc trong tài liệu bàn giao chỉ dùng khi chuyển thay đổi sang bản Git tương ứng của nhóm.
