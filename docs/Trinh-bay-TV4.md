# Thành viên 4 — Quản trị nền và kiểm thử eHealthCare

## Phần trình bày khoảng ba phút

**Mở đầu**

Em phụ trách ba nghiệp vụ quản trị. Lịch trực cung cấp bác sĩ và phòng cho Kiosk. Danh mục chuyên khoa, thuốc và cấu hình bảo hiểm cung cấp dữ liệu để lập phiếu khám, kê đơn và tính tiền. Em sẽ minh họa cách hệ thống kiểm soát thay đổi khi đã có dữ liệu phát sinh.

**Phút đầu — UC03, phân công bác sĩ**

Ở Bác sĩ & ca trực, lọc khoa Nhi, mở BS002 để chỉ sáu ô bắt buộc, ô trạng thái và mã chỉ đọc. Đóng biểu mẫu. Chọn ngày mai, phân công BS002 vào ca Sáng, phòng P102. Thử phân công BS003 cùng phòng để thấy lỗi trùng phòng. Sau đó thử cho BS002 tạm nghỉ. Hệ thống yêu cầu xử lý lịch chưa kết thúc. Nếu một lịch đã bắt đầu hoặc đã có lượt, cả giao diện và yêu cầu gửi trực tiếp tới máy chủ đều phải tuân theo E5d.

**Phút thứ hai — UC04, kiểm soát tồn kho**

Mở Kho thuốc và lần lượt chọn bộ lọc Hết hàng, Sắp hết. T004 có 0 chai nên báo Hết hàng. T002 có 20 viên nên báo Sắp hết. Nhập thêm một viên T002 và chỉ ra tồn mới là 21. Đơn giá và tồn kho được cập nhật bằng hai thao tác riêng. Khi sửa giá, hệ thống giữ nguyên tồn hiện tại. Khi ngừng dùng thuốc, bản ghi vẫn còn để đọc lại đơn cũ.

**Phút cuối — UC05 và BR20**

Trên M12, chỉ ba ô bằng 0 của KBH. Gõ thử phí BH1, bấm Khôi phục mặc định để thấy 100.000 đ và 5 ca trên bản nháp. Bấm Hủy thay đổi để nạp lại dữ liệu đã lưu. Chọn một ca đang không chạy mà ngày mai đã có lịch trống. Tách 15 phút đầu thành ca phụ bằng nút Thêm ca. Ví dụ nếu ca Sáng đang rảnh, đặt ca phụ 07:00–07:15 và dời giờ bắt đầu ca Sáng sang 07:15. Lưu khi chưa đánh dấu chuyển lịch để thấy số lịch cần chuyển. Sau khi xác nhận, mã ca mới được tạo, mã lịch trực được giữ. Mở truy vấn dưới đây và chỉ ra nhân viên thực hiện, mã ca cũ, mã mới cùng các lịch đã chuyển. Nếu ghi nhật ký lỗi, hệ thống hoàn tác cả giao dịch. Sau demo, dùng Khôi phục mặc định, đánh dấu xác nhận và lưu để về 5 ca khi ca phụ chưa có lịch.

## Truy vấn minh họa chỉ đọc

```sql
SELECT TOP (10) MaLog, ThoiDiem, MaNhanVien, HanhDong, DoiTuong,
       MaDoiTuong, GiaTriCu, GiaTriMoi, ISJSON(GiaTriMoi) AS JsonHopLe
FROM NhatKyHeThong
WHERE DoiTuong IN ('ChuyenKhoa','Thuoc','CaTruc','LoaiBaoHiem')
ORDER BY MaLog DESC;

SELECT c.MaCaTruc, c.TenCaTruc, c.GioBatDau, c.GioKetThuc, c.TrangThai,
       l.MaLichTruc, l.NgayTruc, l.MaBacSi, l.MaPhongKham
FROM CaTruc c LEFT JOIN LichTruc l ON c.MaCaTruc = l.MaCaTruc
ORDER BY c.ThuTu, l.NgayTruc;
```

## Câu hỏi dễ gặp khi bảo vệ

**Vì sao đổi giờ cần mã ca mới?**

Nếu sửa trực tiếp giờ trên ca đã được tham chiếu, mọi lịch cũ sẽ hiện giờ mới. Giữ mã ca cũ và chuyển riêng lịch tương lai chưa có lượt giúp truy lại lịch sử. Ca chưa có lịch có thể cập nhật tại chỗ.

**Vì sao vẫn kiểm tra trùng khi SQL đã có UNIQUE?**

Phần nghiệp vụ trả thông báo cụ thể cho người quản lý. Hai khóa duy nhất trong SQL Server bảo vệ dữ liệu khi có yêu cầu đồng thời. Thao tác ghi còn dùng khóa trong giao dịch.

**Xử lý ca Khuya như thế nào?**

Ca bắt đầu 21 giờ ngày D và kết thúc 7 giờ ngày D+1. Lúc 0 giờ 01, lịch vẫn thuộc D. Đúng 7 giờ, ca Khuya kết thúc. Mỗi thời điểm chỉ thuộc một ca theo khoảng nửa mở.

**Ai thực hiện Nhật ký hệ thống?**

TV3 cung cấp dịch vụ chung. TV4 tạo dữ liệu trước và sau, lấy mã nhân viên từ phiên đăng nhập và gọi dịch vụ ở UC04, UC05. Kiểm thử dùng mã nhân viên không có thật để chứng minh lỗi khóa ngoại nhật ký làm giao dịch đổi ca thất bại toàn bộ.

**Kết quả đã kiểm tra đến đâu?**

Bộ Maven chạy với JDK 21 và SQL Server 2022 gồm 40 bài đạt, trong đó có 37 bài tích hợp TV4, 2 bài về ranh giới thời gian và 1 bài khởi động. Trên DB thử, hai lần reset đã xác nhận mất 50 và 77 ms. Thử thiếu xác nhận bị chặn.

Trong một lần thử cục bộ, cửa sổ thứ hai nhận tín hiệu đổi lịch sau 0,65 giây kể từ thao tác lưu. Cần đo lại tới lúc hiển thị dữ liệu thực tế trên M03 và M05a khi ghép nhóm. Bộ Excel gồm 65 tình huống cho toàn hệ thống. LAN, WebSocket, in, báo cáo M13 và phục hồi dữ liệu cần kiểm chứng trên bản tích hợp.

## Tờ tra cứu dữ liệu diễn tập

Mật khẩu của bốn tài khoản trên DB demo mới là `123456`. Tài khoản `admin` quản trị, `bacsi1` gắn BS001, `quaythuoc1` dành cho quầy và `khoatest` bị khóa. Trên máy đã có tài khoản từ trước, thông tin đăng nhập cũ được giữ lại.

| Thẻ | Bệnh nhân | Gói | Tình huống ngay sau reset |
|---|---|---|---|
| THE001 | BN001 | BH1 | Cháu, dùng cho luồng có kê đơn |
| THE002 | BN002 | BH2 | Cháu, ngày mai tròn 15 tuổi |
| THE003 | BN003 | KBH | Anh, vừa tròn 15 tuổi, dùng cho luồng không đơn |
| THE004 | BN004 | BH1 | Chị, ngày mai tròn 60 tuổi |
| THE005 | BN005 | BH2 | Ông, vừa tròn 60 tuổi |
| THE006 | BN006 | BH1 | Thẻ hết hạn, sau gia hạn xưng Bà |

Dùng khoa NOI, BS001 và phòng P101 cho luồng thông suốt vì BS001 có lịch cả năm ca. BH1 mặc định chi trả 50% với trần 500.000 đ. Khám 120.000 đ cộng một viên T001 giá 1.501 đ tạo tổng 121.501 đ. Tiền BH bằng 60.750,5 đ, làm tròn thành 60.751 đ, còn thu 60.750 đ. BH2 chi trả 80%, trần 1.000.000 đ. THE003 không có BH nên thu đủ 120.000 đ khi chỉ khám. Sau hai lượt, M13 phải cho thực thu 180.750 đ. Thực hiện phần thay đổi cấu hình sau luồng thu tiền hoặc reset DB demo trước khi diễn tập lại.
