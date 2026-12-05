# LOOPBOX Studio 3.0

Bản nâng cấp giao diện và trải nghiệm của prototype LOOPBOX v2.0.

## Chạy nhanh
- Mở `index.html` trong trình duyệt hoặc chạy VS Code Live Server. Khuyến nghị localhost/HTTPS để Web Crypto và camera hoạt động.
- Trang chủ: chuyển 3 chế độ mô hình tủ, xem giải pháp và quy trình, chọn vai trò demo hoặc đăng ký.
- Demo: Khám phá bản demo → chọn vai trò trong thanh bên. Admin → Phân tích vận hành → Xuất CSV.
- Sáng/tối: nút biểu tượng mặt trăng/mặt trời. Dữ liệu và cài đặt lưu trong trình duyệt.
- Tài khoản mẫu: 0901234567 / demo123; OTP mẫu LB26001: 826419.

## Phạm vi kiểm thử
Đã chạy kiểm thử giao diện Chromium với dữ liệu lưu trữ mô phỏng trong môi trường kiểm thử: đăng ký, chuyển vai trò, nhận hàng/OTP, gửi hàng, hoàn trả, phân loại bao bì, di chuyển tủ, offline, biểu đồ và xuất CSV. Đã kiểm tra kích thước desktop 1440px và mobile 390px. Đăng ký trong kiểm thử dùng hàm PBKDF2 tương đương qua test harness do môi trường trình duyệt chặn truy cập localhost/file; chưa kiểm tra trên thiết bị thật.

## Giới hạn
Chưa có kết nối Firebase, ESP32, GPS thực, SMS, camera thật hay hosting công khai. Không sử dụng dữ liệu thật hoặc bảo vệ hàng hóa thật bằng bản demo. Các KPI lấy từ dữ liệu demo, không phải bằng chứng hiệu quả thực địa. Không có tuyên bố định giá thương mại. Mô hình tủ minh họa dạng SVG isometric, không phải CAD kỹ thuật.

## Tài liệu nghiệp vụ từ phiên bản trước
# LOOPBOX – Web App demo 2.0

## Chạy ngay
- Mở `index.html` bằng Chrome hoặc Edge trên máy tính. Không cần cài thư viện.
- Hoặc mở thư mục bằng VS Code và dùng Live Server. Nếu đã có Python, chạy `python -m http.server 8000` trong thư mục, rồi mở `http://localhost:8000`.
- Để dùng trên điện thoại, triển khai file trên một dịch vụ hosting HTTPS. Mã QR camera chỉ hoạt động khi trình duyệt hỗ trợ BarcodeDetector và cho phép camera; luôn có lựa chọn nhập mã thủ công.

Tài khoản mô phỏng: 0901234567 / demo123. Chọn vai trò ở mục **Trải nghiệm không cần đăng ký**. Chỉ tài khoản mẫu có thể chuyển vai trò. Không nhập dữ liệu khách hàng thật.

## Tài khoản mới (v2.0)
- Chọn Đăng ký, nhập tên, số điện thoại thử nghiệm, email tùy chọn, mật khẩu từ 8 ký tự có chữ và số; xác nhận mật khẩu. Số điện thoại phải duy nhất.
- Tài khoản mới mặc định là khách hàng. Có thể yêu cầu quyền shipper ngay khi đăng ký hoặc trong trang Tài khoản. Đăng xuất, vào demo Quản trị / tủ → Tài khoản → Duyệt shipper; đăng nhập lại bằng tài khoản vừa tạo để trải nghiệm quyền shipper.
- Hồ sơ cho phép đổi tên/email, đổi mật khẩu bằng mật khẩu cũ; số điện thoại cố định để giữ liên kết với đơn hàng. Tìm đơn theo mã, lọc trạng thái, xem thông báo và FAQ.
- Mật khẩu tài khoản mới được dẫn xuất bằng Web Crypto PBKDF2-SHA256 với salt ngẫu nhiên. Nếu mở file trực tiếp không hoạt động, dùng localhost hoặc HTTPS. Chức năng này không phải xác thực máy chủ; người dùng có thể sửa dữ liệu trình duyệt và vào demo quản trị, vì vậy không dùng với dữ liệu thật.
- Chưa có gửi SMS/email khôi phục, xác minh danh tính, Firebase Auth, đồng bộ nhiều thiết bị hoặc phân quyền phía máy chủ. Tài khoản và đơn hàng chỉ lưu trên cùng trình duyệt/origin. Khôi phục dữ liệu giao nhận mẫu chỉ dành cho demo quản trị và không xóa tài khoản đăng ký.


## Kịch bản thuyết trình
1. Shipper: tạo đơn, nhập tên và số điện thoại mẫu 0901234567, chọn ngăn A02–A04. Nhấn dùng mã thử nghiệm, xác thực, đặt hàng, đóng cửa. Hệ thống sinh OTP.
2. Khách hàng: chọn Đơn hàng, nhận đơn mới, sử dụng QR thử nghiệm và OTP hiển thị, mở ngăn, lấy vật ra khỏi ngăn và đóng cửa. Có sẵn đơn LB26001 (OTP 826419) để thử ngay.
3. Hàng hoàn: tại đơn đã nhận, đăng ký trả hàng, gửi vào A05. Quản trị hoặc shipper thu hồi.
4. Tuần hoàn: khách hàng gửi bao bì vào A06. Chuyển sang quản trị, chọn Tuần hoàn, xác minh đạt yêu cầu, lấy vật và đóng cửa; tài khoản nhận 10 điểm. Bao bì không đạt được chuyển phân loại/tái chế, không cộng điểm.
5. Quản trị: điều khiển tủ, mô phỏng offline, cảnh báo cửa mở; ở Vị trí tủ, chọn điểm đến, bắt đầu di chuyển và dừng. Hệ thống chặn mở ngăn khi đang chạy/offline.
6. Quản trị / tủ > Tài khoản > Khôi phục dữ liệu giao nhận mẫu để bắt đầu lại.

## Phạm vi bản thử nghiệm
- Dữ liệu được lưu bằng localStorage; đồng bộ thay đổi giữa tab cùng origin nếu trình duyệt hỗ trợ. Không có đồng bộ qua Internet.
- Đăng nhập tài khoản mới hoạt động cục bộ; phân quyền, khóa, GPS và cảm biến chỉ là mô phỏng. QR chứa mã điểm dừng thật ở dạng QR nhưng không phải khóa bí mật; OTP hiển thị trong giao diện để trình diễn, không có SMS.
- Bản đồ là sơ đồ minh họa; các tọa độ là dữ liệu mẫu. Không phải vị trí đang hoạt động của một tủ thật.
- A01–A04: giao nhận, A05: hàng hoàn, A06: bao bì. 6 ngăn và 10 điểm/bao bì là giả định thiết kế có thể thay đổi trong mã.
- Đây là prototype, không dùng để điều khiển khóa bảo vệ hàng hóa thật. Không nối ESP32 trực tiếp vào dữ liệu localStorage.

## Triển khai lên Firebase Hosting (chỉ để công bố giao diện demo)
1. Tạo dự án LOOPBOX tại https://console.firebase.google.com/.
2. Cài Node.js và Firebase CLI (`npm install -g firebase-tools`).
3. Trong thư mục này chạy `firebase login`, rồi `firebase use --add` để chọn dự án của nhóm.
4. Chạy `firebase deploy --only hosting`. Cấu hình firebase.json đã đặt thư mục public là thư mục hiện tại và loại trừ tài liệu nội bộ.
5. Mở URL Hosting do Firebase trả về. Hosting không đồng nghĩa với việc ứng dụng đã được nối Realtime Database.

## Kiến trúc tích hợp Firebase + ESP32 (giai đoạn tiếp theo)
Xem `INTEGRATION.md`. File `database.rules.json` mặc định từ chối toàn bộ truy cập từ client, an toàn khi khởi tạo; chỉ thay đổi khi đã viết và kiểm thử backend/phân quyền thực tế. Không có khóa API, thông tin xác thực hoặc firmware được cài sẵn.

## Kiểm thử đã thực hiện
- Kiểm tra cú pháp JavaScript bằng Node.
- Chạy trình duyệt Chromium với HTML được nạp trực tiếp trong môi trường kiểm thử (storage được giả lập do hạn chế truy cập URL cục bộ): nhận hàng sai/đúng OTP; kiểm tra cảm biến trước khi đóng; tạo đơn; trả hàng; xác minh bao bì và cộng điểm; thu hồi hàng hoàn; thay đổi vị trí và offline. Không có lỗi JavaScript trong các luồng đã thử.
- Kiểm tra bố cục ở độ rộng 390px: không tràn ngang. Chưa kiểm thử camera trên thiết bị thật, lưu trữ thật qua tải lại trang, hoặc kết nối Firebase/ESP32.
