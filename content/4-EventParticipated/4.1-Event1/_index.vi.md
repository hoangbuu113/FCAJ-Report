---
title: "Cloud Mastery × FCAJ — CloudOps"
date: 2026-12-12
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

Ngày **12/12/2026**, mình tham dự workshop **Cloud Mastery × FCAJ** về CloudOps tại **tầng 26, Bitexco**. Chương trình do Đại học FPT phối hợp cùng First Cloud AI Journey (FCAJ).

### Ảnh check-in

![Ảnh check-in buổi Cloud Mastery × FCAJ ngày 12/12/2026 tại Bitexco](/images/4-Event/event-2026-12-12.jpg)

### Nội dung buổi workshop

- **Phát hành an toàn** · Duy Khánh chia sẻ cách đưa kiểm tra bảo mật vào sớm và trình bày các phương án triển khai Rolling, Blue/Green và Canary.
- **Tự động hóa vận hành trên AWS** · Phúc Khang trình bày cách xây dựng môi trường tự phục vụ, thử lỗi trong phạm vi kiểm soát với AWS FIS và hướng đến tự động phục hồi.
- **Kết nối mạng nhiều tài khoản** · Lê Lực và Duy Khiêm phân tích khi nào dùng VPC Peering, khi nào cần AWS Transit Gateway và cách kết hợp kết nối với hạ tầng tại chỗ.
- **Ứng phó khi một Availability Zone gặp sự cố** · Đỗ Hoàng Hiếu giải thích tình huống lỗi xám, chuẩn bị năng lực dự phòng và vai trò của ARC Zonal Shift.

### Liên hệ với đồ án

Điểm mình có thể áp dụng là xác định trước tín hiệu cần theo dõi và cách kiểm tra phục hồi khi thử lỗi. Trong đồ án chất lượng không khí, mình dùng ý này để giải thích hai phép thử của nhóm. Một phép thử đo thời gian Heartbeat phát hiện sự cố trên QA. Phép còn lại kiểm tra email ALARM và OK có đến nơi.
