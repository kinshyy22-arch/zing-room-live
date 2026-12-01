# ZING ROOM LIVE — bộ khởi tạo miễn phí

Bộ này gồm website khách + nhân viên, 20 phòng P01–P20, cập nhật trực tiếp bằng Firebase Realtime Database, yêu cầu đặt phòng và xử lý booking.

## 1) Cấu hình Firebase (làm một lần)

1. Vào https://console.firebase.google.com/ và tạo project mới: `zing-room-live` (hoặc tên khác).
2. Thêm ứng dụng Web, sao chép `firebaseConfig`.
3. Bật **Realtime Database**, chọn location gần Việt Nam (ví dụ Singapore nếu được cung cấp).
4. Bật **Authentication > Sign-in method > Email/Password**.
5. Tạo tài khoản nhân viên trong Authentication > Users.
6. Mở Realtime Database > Rules, dán nội dung file `database.rules.json` và Publish.
7. Trong Realtime Database > Data, thêm quyền quản trị:
   `admins` → `[UID nhân viên]` → `true`
   (UID lấy trong Authentication > Users).
8. Mở `index.html`, thay các giá trị `YOUR_API_KEY`, `YOUR_PROJECT`, `YOUR_APP_ID`, `authDomain`, `databaseURL` bằng cấu hình thật.
9. Thay `https://zalo.me/` bằng link cộng đồng Zalo của Zing.

## 2) Đưa website lên mạng miễn phí bằng GitHub Pages

1. Tạo tài khoản GitHub nếu chưa có.
2. Tạo repository mới, ví dụ `zing-room-live`.
3. Upload `index.html` vào thư mục gốc.
4. Vào Settings > Pages > Deploy from a branch > `main` > `/ (root)` > Save.
5. GitHub Pages sẽ cấp một đường dẫn dạng `https://TEN-TAI-KHOAN.github.io/zing-room-live/`.
6. Ghim đường dẫn này trong cộng đồng Zalo và tạo QR từ đường dẫn.

## 3) Cách sử dụng

- Khách mở website: xem trạng thái 20 phòng, gửi yêu cầu booking hoặc bấm nút Zalo.
- Nhân viên mở tab **Nhân viên**, đăng nhập email/mật khẩu đã cấp.
- Chọn trạng thái phòng: Trống, Đang hát, Sắp trống, Đang vệ sinh, Bảo trì.
- Có thể ghi giờ dự kiến có phòng và ghi chú nội bộ.
- Khách đang mở trang sẽ nhận cập nhật tự động.
- Nhân viên xem yêu cầu đặt phòng và xác nhận/từ chối.

## 4) Lưu ý bảo mật và vận hành

- Không chia sẻ tài khoản nhân viên cho khách.
- Chỉ cấp UID trong node `admins` cho nhân viên/quản lý được phép sửa phòng.
- Khách có thể tạo booking công khai; không có quyền đọc danh sách booking.
- Không ghi thông tin nhạy cảm vào ghi chú nội bộ.
- Đây là bộ khởi tạo, chưa được kết nối với Firebase project của Zing vì cần tài khoản/project do chủ sở hữu tạo.
- Quy tắc bảo mật là nền tảng ban đầu; trước khi chạy chính thức nên thử bằng một tài khoản khách và một tài khoản nhân viên, kiểm tra khách không đọc được booking và không sửa được phòng.
- Firebase Spark và GitHub Pages có giới hạn sử dụng miễn phí; nếu vượt giới hạn, dịch vụ có thể yêu cầu nâng cấp.
- Zalo deep-link hiện dùng link cộng đồng chung. Thay bằng link nhóm hoặc OA chính thức của Zing để khách đi đúng nơi.
