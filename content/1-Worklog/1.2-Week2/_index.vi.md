---
title: "Tuần 2 · Phân quyền cho tác vụ theo lịch"
date: 2026-12-25
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**19/10/2026 – 25/10/2026**

## 22/10/2026 · Tách quyền gọi hàm và quyền ghi dữ liệu · Ngày văn phòng

Mình lập bảng quyền cho luồng Scheduler → Lambda → S3. Scheduler cần quyền gọi đúng hàm, còn Lambda dùng execution role để ghi đúng prefix dữ liệu. Để kiểm tra quyền tối thiểu, mình chọn một trường hợp ghi vào prefix được phép và một trường hợp ghi ngoài phạm vi.

[AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)
