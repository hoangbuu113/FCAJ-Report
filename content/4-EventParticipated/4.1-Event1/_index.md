---
title: "Cloud Mastery × FCAJ — CloudOps"
date: 2026-12-12
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

On **12 December 2026**, I attended the **Cloud Mastery × FCAJ** CloudOps workshop on **floor 26 at Bitexco**. FPT University and First Cloud AI Journey (FCAJ) collaborated on the event.

### Check-in photo

![Check-in photo from Cloud Mastery × FCAJ at Bitexco on 12 December 2026](/images/4-Event/event-2026-12-12.jpg)

### Workshop sessions

- **Safer releases** · Duy Khánh discussed earlier security checks and introduced Rolling, Blue/Green and Canary deployments.
- **Cloud operations automation on AWS** · Phúc Khang covered self-service environments, controlled fault experiments with AWS FIS and approaches to automated recovery.
- **Networks across accounts** · Lê Lực and Duy Khiêm described when to use VPC Peering or AWS Transit Gateway and how to incorporate on-premises connectivity.
- **Responding to an Availability Zone failure** · Đỗ Hoàng Hiếu discussed gray failures, spare capacity and ARC Zonal Shift.

### Connection to the project

I can apply the workshop's approach by deciding what signal to observe and how to check recovery before a fault test. In the air quality project, this helps explain our two checks. One measured how long Heartbeat took to detect a failure in QA. The other verified delivery of the ALARM and OK emails.
