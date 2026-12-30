---
title: "Tuần 3 · Dự toán từ số lượt chạy"
date: 2026-12-25
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**26/10/2026 – 01/11/2026**

## 27/10/2026 · Lập các đầu vào cho dự toán AWS · Ngày văn phòng

Mình liệt kê số lượt Lambda mỗi tháng, lượng dữ liệu giữ trên S3 và phần log phát sinh khi mỗi lượt chạy. Với lịch mỗi giờ, mình dùng 720 lượt làm giả định cho tháng 30 ngày và ghi riêng trường hợp nạp lịch sử. Mình phân biệt số ước tính dùng để so phương án và số chi tiêu cần theo dõi qua AWS Budgets.

[AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) · [EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
