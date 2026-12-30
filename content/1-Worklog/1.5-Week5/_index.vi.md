---
title: "Tuần 5 · Tổ chức dữ liệu ngày và chạy lại"
date: 2026-12-25
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**09/11/2026 – 15/11/2026**

## 10/11/2026 · Tổ chức tệp theo điểm và ngày Việt Nam · Ngày văn phòng

Mình phân tích trường hợp dữ liệu đi qua nửa đêm ở Việt Nam trong khi thời gian UTC vẫn là ngày hôm trước. Mình phác khóa S3 theo điểm và ngày địa phương, đồng thời giữ timestamp UTC trong bản ghi để đối chiếu log. Khi xử lý lại một ngày, mình dùng cùng khóa để thay phiên bản của ngày đó và kiểm tra giờ bị trùng.

[AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) · [Data Contract v1](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/DATA-CONTRACT.md)
