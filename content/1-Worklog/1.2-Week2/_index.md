---
title: "Week 2 · Permissions for scheduled tasks"
date: 2026-12-25
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**19 Oct 2026 – 25 Oct 2026**

## 22 Oct 2026 · Separate invoke and write permissions · Office day

I mapped the permissions along the Scheduler → Lambda → S3 flow. Scheduler needs to invoke the designated function, and Lambda uses its execution role to write to the data prefix. I outlined one write inside the allowed prefix and another outside it as least-privilege checks.

[AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)
