---
title: "Week 3 · Estimating cost from scheduled runs"
date: 2026-12-25
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**26 Oct 2026 – 1 Nov 2026**

## 27 Oct 2026 · List the inputs for an AWS cost estimate · Office day

I listed the monthly Lambda runs, the volume of S3 data and the logs produced by each run. An hourly schedule gave me a starting assumption of 720 runs in a 30-day month, with the historical load recorded separately. I distinguished the estimate used for design comparisons from the spending tracked in AWS Budgets.

[AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) · [EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
