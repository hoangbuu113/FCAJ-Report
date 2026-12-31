---
title: "Week 10 · Sydney deployment and alert verification"
date: 2026-12-25
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**14 Dec 2026 – 20 Dec 2026**

## 19 Dec 2026 · Using AI and writing prompts

The FCAJ Portal calendar shows **Checked In** on 19 December. The session covered using AI to analyse problems and writing prompts that specify the context, task and expected result. [Event notes and attendance photo](../../4-eventparticipated/4.2-event2/)

## Documented project milestones

### 14 Dec 2026 · Sydney deployment

I held the DEPLOY-01 turn and approved the change set for the `aqi-pipeline` stack in Sydney. The team recorded two Scheduler runs covering all 34 locations, the 90-day backfill and the Athena checks.

[Task Board](https://github.com/thiujt/AWS-Project/blob/74e0e289eb95a450b10724e4b44c9e4d4aeff4c9/air-quality-pipeline/docs/TASK-BOARD.md) · [Triển khai Sydney](https://github.com/thiujt/AWS-Project/commit/3351cb8) · [Ingest](https://github.com/thiujt/AWS-Project/commit/4eb6c1c)

### 15 Dec 2026 · Email alert test

I confirmed receipt of both the ALARM and OK test emails sent from CloudWatch through SNS. The team recorded the CloudFront dashboard checks in the same review.

[CloudFront](https://github.com/thiujt/AWS-Project/commit/f232e9e) · [SNS](https://github.com/thiujt/AWS-Project/commit/351d5e6)

### 17 Dec 2026 · T11 retest and Heartbeat update

I approved the T11 retest on AWS and approved the Heartbeat change set after the team checked its scope. The QA retest used nine 15-minute periods to measure alert and recovery times.

[T11 QA](https://github.com/thiujt/AWS-Project/commit/78f9ad3) · [Nghiệm thu Phase 6–7](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/PHASE-6-7-CHECKLIST.md)

The QA alarm entered ALARM after **2 hours, 15 minutes and 17 seconds**. The production update reached `UPDATE_COMPLETE` at 23:13 Vietnam time. [CloudFormation rollout](https://github.com/thiujt/AWS-Project/commit/c508bab)

### 18 Dec 2026 · Post-update run

The production rollout record shows that the 00:05 run on 18 December wrote all 34 locations. Heartbeat returned to OK after fresh data arrived.

[Heartbeat production](https://github.com/thiujt/AWS-Project/commit/c508bab)
