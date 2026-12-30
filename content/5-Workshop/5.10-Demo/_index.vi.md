---
title : "Demo"
date : 2026-12-24
weight : 10
chapter : false
pre : " <b> 5.10. </b> "
---

#### Hệ thống đang chạy

**Link:** [https://d24mmvmp0on6hb.cloudfront.net/](https://d24mmvmp0on6hb.cloudfront.net/)

Stack production `aqi-pipeline` triển khai tại Sydney ngày 14/12/2026 để phục vụ demo trực tiếp. Nhóm dự kiến lưu báo cáo và video rồi thống nhất thời điểm dọn tài nguyên sau demo. Xem [quy trình dọn](../5.9-cleanup/).

![Dashboard trên CloudFront](/images/5-Workshop/5.4-Publish-and-load-data/dashboard.png)

#### Kịch bản demo (khoảng 3 phút)

| Bước | Thao tác | Điều cần thấy |
|---|---|---|
| 1 | Mở link CloudFront | Dòng "Cập nhật lúc …" cách hiện tại không quá 1 giờ. Lambda chạy phút thứ 5 mỗi giờ |
| 2 | Nhìn phần đầu trang | Màu nền đổi theo mức AQI của tỉnh đang chọn |
| 3 | Chọn một tỉnh khác trong bảng xếp hạng 34 tỉnh | Cả trang cập nhật, địa chỉ có thêm `?location=` |
| 4 | Sao chép địa chỉ có `?location=`, mở ở tab mới | Trang mở đúng tỉnh đó, dùng được để chia sẻ |
| 5 | Kéo xuống bản đồ | Có quần đảo Hoàng Sa và Trường Sa |
| 6 | Kéo xuống phần lịch sử, đổi biểu đồ 24 giờ / 3 ngày / 7 ngày | Thư viện biểu đồ chỉ tải khi cuộn gần tới phần này |
| 7 | Mở DevTools → Network, tải lại trang | Dữ liệu đến từ một tệp `dashboard.json`; mọi request đều cùng domain (CSP `default-src 'self'`) |
| 8 | Mở trang Giới thiệu | Giải thích nguồn dữ liệu và thang AQI |

#### Video demo của nhóm

Video demo trên stack production dài 5 phút 12 giây, lưu trong repo nhóm ngày 23/12/2026. [Video demo](https://d24mmvmp0on6hb.cloudfront.net/workshop/demo.mp4) ? [B?n l?u tr?n GitHub](https://github.com/thiujt/AWS-Project/blob/ddb9591e143b94d0f075a0b7a0f035bc6e8b55cb/workshop/demo.mp4)

{{% notice note %}}
Video dùng giao diện Sky do bạn cùng nhóm thiết kế và bản cập nhật ưu tiên hiện AQI trước, tải biểu đồ khi cuộn tới.
{{% /notice %}}
