---
title: "Tuần 10 · Triển khai Sydney và kiểm thử cảnh báo"
date: 2026-12-25
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**14/12/2026 – 20/12/2026**

## 19/12/2026 · Ứng dụng AI và viết prompt

Lịch FCAJ Portal ghi **Checked In** ngày 19/12. Trong buổi chia sẻ này, mình tìm hiểu cách dùng AI để phân tích vấn đề và cách viết prompt có đủ bối cảnh, yêu cầu và kết quả mong đợi. [Ghi chú sự kiện và ảnh tham dự](../../4-eventparticipated/4.2-event2/)

## Mốc dự án có minh chứng

### 14/12/2026 · Triển khai tại Sydney

Mình giữ lượt DEPLOY-01 và duyệt change set cho stack `aqi-pipeline` tại Sydney. Biên bản của nhóm ghi nhận hai lượt Scheduler thu thập đủ 34 điểm, cùng kết quả nạp 90 ngày và kiểm tra Athena.

[Task Board](https://github.com/thiujt/AWS-Project/blob/74e0e289eb95a450b10724e4b44c9e4d4aeff4c9/air-quality-pipeline/docs/TASK-BOARD.md) · [Triển khai Sydney](https://github.com/thiujt/AWS-Project/commit/3351cb8) · [Ingest](https://github.com/thiujt/AWS-Project/commit/4eb6c1c)

### 15/12/2026 · Thử luồng cảnh báo qua email

Mình xác nhận đã nhận cả email thử ALARM lẫn OK từ CloudWatch qua SNS. Nhóm lưu kết quả kiểm tra dashboard CloudFront trong cùng đợt nghiệm thu.

[CloudFront](https://github.com/thiujt/AWS-Project/commit/f232e9e) · [SNS](https://github.com/thiujt/AWS-Project/commit/351d5e6)

### 17/12/2026 · Thử lại T11 và cập nhật Heartbeat

Mình duyệt thử lại T11 trên AWS và duyệt change set cập nhật Heartbeat sau khi nhóm đối chiếu phạm vi thay đổi. Phép thử trên QA dùng 9 kỳ 15 phút để đo thời gian cảnh báo và phục hồi.

[T11 QA](https://github.com/thiujt/AWS-Project/commit/78f9ad3) · [Nghiệm thu Phase 6–7](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/PHASE-6-7-CHECKLIST.md)

Alarm QA chuyển ALARM sau **2 giờ 15 phút 17 giây**. CloudFormation ghi production đạt `UPDATE_COMPLETE` lúc 23:13 giờ Việt Nam. [CloudFormation rollout](https://github.com/thiujt/AWS-Project/commit/c508bab)

### 18/12/2026 · Kiểm tra lượt chạy sau cập nhật

Biên bản sau cập nhật ghi nhận lượt 00:05 ngày 18/12 thu thập đủ 34 điểm. Heartbeat trở về trạng thái OK sau lượt chạy.

[Heartbeat production](https://github.com/thiujt/AWS-Project/commit/c508bab)
