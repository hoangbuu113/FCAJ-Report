---
title : "Overview and architecture"
date : 2026-12-24
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

#### Questions the system answers

+ **Right now:** what is the AQI in my province, which category is it in, and which province is worst?
+ **Recent days:** how do AQI and PM2.5 change hour by hour, and which hour of the day is usually worst?
+ **Long term:** over 90 days, how many days did each province exceed the WHO 24-hour PM2.5 guideline (15 µg/m³)?

The dashboard answers the first two. The third is SQL in Athena.

The source is the [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api), a free API that serves output from the European **CAMS model**. Because it is model data, values can differ from the nearest ground station. Each province uses one representative coordinate, usually its administrative centre.

#### Architecture diagram

![Architecture of the 34-location system in Sydney](/images/5-Workshop/5.1-Workshop-overview/architecture.png)

This diagram matches the architecture in the team repository. [Draw.io file](/images/5-Workshop/5.1-Workshop-overview/architecture.drawio) · [XML export](/images/5-Workshop/5.1-Workshop-overview/architecture.xml)

##### AWS Console verification

Open **Resources** for the `aqi-pipeline` stack in Sydney to compare the architecture diagram with the deployed resources.

{{< console file="5.3-cfn-resources.png" alt="CloudFormation lists 26 resources in the aqi-pipeline stack, including AWS Glue, SNS, CloudWatch, Athena, S3 and Lambda." >}}

| Step | Where | What happens |
|---|---|---|
| ① | EventBridge Scheduler | At minute 05 of every hour (Vietnam time) it invokes Lambda with `{"mode":"hourly"}` |
| ② | Lambda ↔ Open-Meteo | Fetches 34 locations in 5 batches of up to 8 parallel requests |
| ③ | Lambda → S3 data bucket | Rewrites yesterday and today for each location as JSON Lines |
| ④ | Lambda → S3 web bucket | Writes one `data/dashboard.json` with 7 days for all 34 locations |
| ⑤ | CloudFront → browser | Serves HTML/CSS/JS and the JSON over HTTPS; the bucket is never public |
| — | Athena + Glue | SQL directly on the data bucket |
| — | CloudWatch + SNS | Logs and metrics, alarms, email |

#### How the data is laid out

```text
raw/air_quality/city=hanoi/dt=2026-12-20/data.jsonl   ← 24 lines, one per hour
raw/air_quality/city=hanoi/dt=2026-12-21/data.jsonl
...
data/dashboard.json                                    ← web bucket, overwritten hourly
```

Each run rewrites **whole days** instead of appending one line. A later run can fill a missed hour if Open-Meteo returns it and the date is still in the ingest window. See [how Athena uses the `city` and `dt` partitions](../5.6-athena/).

#### My role in the project

| Area | My responsibilities |
|---|---|
| Coverage and frontend | Chose one representative location for each of the 34 provinces and cities. Reviewed the navigation, dashboard identity and placement of the stale-data notice. Approved the interface update. [Worklog](../../1-worklog/) |
| AWS deployment | Held the deployment turn and approved the change set for the Sydney stack. [Deployment record](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/PHASE-2-CHECKLIST.md) |
| Testing and acceptance | Confirmed the SNS subscription and receipt of both ALARM and OK test emails. Approved the T11 retest on QA and the production Heartbeat change. [Test record](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/PHASE-6-7-CHECKLIST.md) |

My teammate was responsible for the Sky design and the Heartbeat root-cause analysis. The Workshop presents the project's deployment, test and performance results.
