---
title: "Week 5 · Daily storage and safe retries"
date: 2026-12-25
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**9 Nov 2026 – 15 Nov 2026**

## 10 Nov 2026 · Organise files by location and Vietnam date · Office day

I worked through a midnight boundary where Vietnam had entered the next day while UTC was still on the previous date. I sketched an S3 key by location and local date, with a UTC timestamp retained for log checks. Reprocessing a day would use the same key, with a separate check for duplicate hours.

[AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) · [Data Contract v1](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/DATA-CONTRACT.md)
