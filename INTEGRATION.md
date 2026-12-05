> V2.0 có đăng ký và đăng nhập cục bộ (PBKDF2), không phải Firebase Auth. Khi triển khai thật, thay toàn bộ luồng xác thực cục bộ và demo quản trị bằng Firebase Auth + custom claims/Cloud Functions, xác minh danh tính và quy tắc truy cập máy chủ. Không nhập thông tin thật vào demo.

# Hướng tích hợp phần cứng và dữ liệu thực tế

## 1. Kiến trúc đề xuất
Web App → Firebase Authentication → Cloud Functions (kiểm tra nghiệp vụ) → Realtime Database → ESP32 (qua API thiết bị có xác thực hoặc kết nối RTDB được cấp quyền riêng). ESP32 gửi lại dữ liệu cửa/cảm biến/GPS → backend xác nhận → cập nhật trạng thái đơn và giao diện.

Không cho Web App tự viết trạng thái khóa, OTP, điểm thưởng, dữ liệu cảm biến hoặc lệnh điều khiển tùy ý. Phân quyền shipper/customer/admin/device phải do backend thiết lập, không lấy từ lựa chọn vai trò trên giao diện demo.

## 2. Cấu trúc dữ liệu đề xuất
| Đường dẫn RTDB | Trường gợi ý |
| --- | --- |
| /users/{uid} | role, displayName, phoneVerified |
| /lockers/{lockerId}/public | siteId, lat, lng, moving, lastSeen, availability |
| /lockers/{lockerId}/slots/{slotId} | kind, doorClosed, occupied, lockState, orderId, updatedAt |
| /orders/{orderId} | customerUid, shipperUid, lockerId, slotId, status, siteId, timestamps |
| /privateOtp/{orderId} | otpHash, expiresAt, attemptCount, usedAt (server only) |
| /commands/{lockerId}/{commandId} | slotId, action, issuedAt, expiresAt, transactionId, status |
| /deviceEvents/{lockerId}/{eventId} | doorClosed, occupied, timestamp, commandId |
| /returns/{returnId} | orderId, reason, status |
| /packaging/{packId} | customerUid, type, status, verifiedBy, verifiedAt |
| /rewards/{uid} | balance, ledger (server writes only) |

## 3. Cloud Functions cần phát triển
- createDelivery: kiểm tra shipper, tìm ngăn trống, giữ chỗ atomically, tạo đơn và log.
- authorizeDeposit: xác thực shipper, mã tủ/QR, quyền trên đơn, trạng thái online, tủ đứng yên; tạo lệnh mở ngăn có thời hạn.
- authorizePickup: xác thực khách hàng và quyền trên đơn, QR, OTP băm, giới hạn số lần thử, thời hạn OTP, chống phát lại; tạo lệnh mở.
- deviceEvent: xác thực thiết bị, chống gửi lại event, kiểm tra transaction và dữ liệu cảm biến. Chỉ xác nhận gửi/nhận khi đã có đúng trình tự cảm biến + cửa đóng; tạo/huỷ OTP khi phù hợp.
- requestReturn, authorizeReturnDeposit, collectReturn: quản lý quyền hàng hoàn.
- authorizePackagingDeposit, verifyPackaging: chỉ cộng điểm một lần sau xác minh, thu hồi và cửa đóng.
- updateLocation: nhận GPS từ thiết bị đã xác thực, ghi thời điểm cập nhật. Kiểm tra heartbeat, vô hiệu mở khóa khi tủ di chuyển/offline.

## 4. ESP32 và cảm biến
Linh kiện gợi ý (chọn theo cơ cấu thật): ESP32, khóa điện/solenoid có nguồn riêng, driver MOSFET hoặc relay phù hợp và bảo vệ tải cảm, cảm biến cửa (reed/Hall), cảm biến vật thể (hồng ngoại hoặc load cell + HX711), module GPS và nguồn DC ổn định. Không cấp khóa trực tiếp từ GPIO. Cần có liên động vật lý và cách mở khẩn cấp do đơn vị vận hành kiểm soát.

Vòng lặp logic thiết bị:
1. Xác thực thiết bị, gửi heartbeat và GPS.
2. Đọc cảm biến cửa và hàng; gửi sự kiện khi thay đổi, kèm transactionId.
3. Nhận lệnh có xác thực, kiểm tra ID, hết hạn, lệnh chưa dùng, đúng tủ/ngăn và điều kiện an toàn.
4. Kích driver khóa theo giới hạn của phần cứng, trả xác nhận nhận lệnh, không giữ kích khóa vô hạn.
5. Đọc lại trạng thái cửa và vật thể. Nếu cửa chưa đóng quá ngưỡng, cảnh báo; khi mất mạng không tự động mở theo lệnh cũ.

Firmware cụ thể cần lựa chọn board, điện áp khóa, kiểu cảm biến, chân GPIO, giao thức xác thực và thiết kế nguồn trước khi viết. Tài liệu này là thiết kế giao tiếp, chưa phải firmware hoàn chỉnh.

## 5. Bảo mật và kiểm thử
- Firebase Auth: tài khoản thật; nếu dùng OTP nhận hàng, không nhầm với OTP đăng nhập. Mã nhận hàng chỉ cấp cho đúng chủ đơn qua kênh bảo mật.
- Không dùng test mode công khai, không nhúng service account hoặc mật khẩu quản trị vào JavaScript/ESP32.
- Quyền đọc theo UID và vai trò; quyền thiết bị chỉ giới hạn vào tủ được cấp; mọi thao tác nhạy cảm do backend kiểm tra. Dùng HTTPS, thời hạn lệnh, giao dịch nguyên tử và nhật ký audit.
- Kiểm thử đơn trùng, hai shipper giữ một ngăn, OTP sai/hết hạn/dùng lại, tủ offline, cửa mở khi di chuyển, cảm biến lỗi và mất điện trước khi kết nối khóa thật.

Tài liệu chính thức để tham khảo: https://firebase.google.com/docs/auth ; https://firebase.google.com/docs/database/security ; https://firebase.google.com/docs/functions ; https://firebase.google.com/docs/hosting .
