---
title: "Week 7 · Investigating stale dashboard readings"
date: 2026-12-25
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**23 Nov 2026 – 29 Nov 2026**

## 27 Nov 2026 · Distinguish cached content from old source data · Office day

I sketched two checks for a dashboard that was still displaying an old reading. First, inspect the timestamp in the JSON to see whether that location has a new record. Then check the CloudFront cache headers to see whether the browser received a stored response. I added a separate check for access through CloudFront OAC with the S3 bucket kept private.

[CloudFront cache](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html) · [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) · [Data Contract v1](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/DATA-CONTRACT.md)
