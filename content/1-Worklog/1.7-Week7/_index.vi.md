---
title: "Tuần 7 · Kiểm tra dữ liệu cũ trên dashboard"
date: 2026-12-25
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**23/11/2026 – 29/11/2026**

## 27/11/2026 · Phân biệt cache cũ với dữ liệu nguồn cũ · Ngày văn phòng

Mình phác hai bước kiểm tra khi dashboard vẫn hiện chỉ số cũ. Đầu tiên, xem thời điểm dữ liệu bên trong JSON để biết điểm đó có bản ghi mới hay chưa. Sau đó, kiểm tra header cache của CloudFront để biết bản xem trên trình duyệt có đang dùng phản hồi đã lưu. Mình ghi thêm cách kiểm tra quyền đọc qua CloudFront OAC và giữ bucket S3 riêng tư.

[CloudFront cache](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html) · [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) · [Data Contract v1](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/DATA-CONTRACT.md)
