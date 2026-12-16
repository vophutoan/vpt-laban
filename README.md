# Bát Trạch Phú Toàn — Xem hướng nhà theo cung mệnh

Ứng dụng web Bát Trạch chạy hoàn toàn trên trình duyệt (không máy chủ, không
cơ sở dữ liệu): nhập ngày sinh và giới tính để xem cung mệnh theo mốc Lập
Xuân, 8 hướng Du Niên tốt/xấu, la bàn Bát Trạch với 24 Sơn, 24 Sao Phúc Đức,
28 Tú và các lớp la kinh nâng cao (120 phân kim, 72 xuyên sơn, 60 thấu địa,
bát sát hoàng tuyền, 24 tiết khí), mặt bằng 2D/3D chấm điểm bố trí, hóa giải
3 tầng, thước Lỗ Ban, màu hợp/kỵ, so sánh hai tuổi, nhiều nhà/dự án, hồ sơ
thành viên, xuất ảnh la bàn/PNG/PDF và link chia sẻ.

- Bản live: https://vophutoan.github.io/vpt-laban/
- Trang chính: https://vophutoan.com/apps/vpt-laban/
- Phiên bản: v1.8.1

## Quy ước của app

- Cung phi tính theo tiết Lập Xuân (không dùng Tết), một công thức cho mọi
  năm; sinh trong ±1 ngày quanh mốc Lập Xuân được cảnh báo hai khả năng và
  hiện cung khả năng thứ hai — cần giờ sinh để quyết định.
- Điểm bố trí /100 là thang điểm do app thiết lập, không phải chuẩn đo lường
  khách quan. Vòng 24 Sao Phúc Đức và 28 Tú chỉ hiển thị/luận giải, không
  cộng trừ điểm.
- Hóa giải là gợi ý bố trí theo nguyên tắc Bát Trạch, ưu tiên kiến trúc
  trước; không hứa hẹn chữa bệnh hay tài lộc.
- Dữ liệu (hồ sơ, dự án, mặt bằng) chỉ lưu trên thiết bị của người dùng
  (localStorage), có xuất/nhập workspace dạng JSON để sao lưu.

## Cấu trúc

Bản GitHub Pages là một file `index.html` duy nhất (kèm `og-image.png`,
`favicon-16.png`, `favicon-32.png`, `apple-touch-icon.png`). Bản đầy đủ
nhiều file (PWA offline, service worker) dùng để triển khai trên
vophutoan.com.
