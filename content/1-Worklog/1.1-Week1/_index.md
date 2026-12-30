---
title: "Week 1 · Hourly data flow"
date: 2026-12-25
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

**14 Oct 2026 – 18 Oct 2026**

## 14 Oct 2026 · Sketch the hourly data flow · Office day

I explored how to run a short scheduled task on AWS. I sketched the flow from EventBridge Scheduler invoking Lambda to Lambda reading an API response and writing the output to S3. I chose a simple check for the exercise. Each result should carry a data timestamp and a location.

[EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) · [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
