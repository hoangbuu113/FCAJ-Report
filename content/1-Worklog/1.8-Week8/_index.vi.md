---
title: "Tuần 8 · Chuẩn bị và bàn giao Phase 1"
date: 2026-12-25
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**30/11/2026 – 06/12/2026**

## 02/12/2026 · Chuyển yêu cầu đồ án thành tiêu chí kiểm thử · Ngày văn phòng

Mình đọc phạm vi ban đầu của Air Quality Pipeline và phác ba bước nghiệm thu. Sau một lượt ingest, mình sẽ so timestamp và số điểm, truy vấn một điểm theo ngày bằng Athena, rồi mở snapshot trên dashboard để đối chiếu. Mỗi bước tương ứng với một đầu ra mình có thể lưu làm minh chứng.

[Master Plan v2.2](https://github.com/thiujt/AWS-Project/blob/74e0e289eb95a450b10724e4b44c9e4d4aeff4c9/AWS_Air_Quality_Pipeline_Master_Plan_v2.2.md) · [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)

## 04/12/2026 · Bàn giao Phase 0 và chốt hợp đồng dữ liệu · Ngày văn phòng

**Công việc có minh chứng**

Phần bàn giao trong PR #1 đưa cấu hình AWS tại Sydney, minh chứng Phase 0, kiểm tra đầu vào API và Data Contract v1 vào repo nhóm. Mình ghi lại quy ước thời gian, cách đặt khóa S3 và điều kiện để nhóm chuyển sang ingest. Task Board đánh dấu HANDOFF-01 đã hoàn thành.

[PR #1 · HANDOFF-01](https://github.com/thiujt/AWS-Project/pull/1) · [Phase 0 và Data Contract](https://github.com/thiujt/AWS-Project/commit/e3f808a) · [Task Board](https://github.com/thiujt/AWS-Project/blob/74e0e289eb95a450b10724e4b44c9e4d4aeff4c9/air-quality-pipeline/docs/TASK-BOARD.md)
