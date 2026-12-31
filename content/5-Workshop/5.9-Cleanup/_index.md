---
title : "Cleanup and conclusion"
date : 2026-12-24
weight : 9
chapter : false
pre : " <b> 5.9. </b> "
---

#### Remove every resource

```bash
node scripts/cleanup.mjs
```

The script asks you to type the stack name, then:

1. Sets the Lambda reserved concurrency to 0 so no run writes more data.
2. Empties both buckets, since CloudFormation cannot delete a bucket that still has objects.
3. Deletes stack `aqi-pipeline` and waits; CloudFront alone takes 5–15 minutes.
4. Confirms the stack is gone.

The team ran this on the QA stack (CloudFormation reported `DELETE_COMPLETE`):

![QA stack cleanup](/images/5-Workshop/cleanup-qa.png)

{{% notice info %}}
The production stack supports the demo and grading. The team will agree on a cleanup date after grading and archive the report and video before removing the stack.
{{% /notice %}}

Check by hand afterwards: no `aqi-pipeline` stack in CloudFormation, no buckets in S3, no distribution in CloudFront, no `aqi-pipeline-*` alarms or `aqi-pipeline-ops` dashboard in CloudWatch. If you are done with SAM, delete the `aws-sam-cli-managed-default` stack too. After 24–48 hours, open **Billing → Bills** to confirm nothing is still being charged.

#### Check on the AWS Console

Region **Asia Pacific (Sydney)**. Screenshots from the team AWS account, Account ID masked.

1. **CloudFormation → Stacks**, **Deleted** filter: the QA stack in `DELETE_COMPLETE`.

{{< console file="5.9-cfn-deleted.png" alt="CloudFormation with the Deleted filter shows the aqi-pipeline-qa stack in DELETE_COMPLETE" >}}

#### Results

+ **218/218 hourly slots** (14–23 Dec 2026) for 34 locations, none incomplete.
+ 3,060 history partitions; 7 Athena queries under the 10 MiB cap.
+ 20 test cases; one failed first, was diagnosed, fixed and re-verified.
+ Cost Explorer recorded USD 0.06514 before credits across the account for 15–21 December 2026 (UTC).

#### Limitations

+ CAMS model data, not station measurements; one representative coordinate per province.
+ Raw data is JSON Lines; 90-day queries over 34 locations must be split to stay under 10 MiB.

#### Next steps

+ Test **Parquet** and measure Athena scan sizes before deciding whether the queries can run without splitting by location.
+ Add real station measurements (OpenAQ) to compare with the model.

#### What I learned

For the Heartbeat test, the team paused the QA schedule and measured how long the alarm took to change state. I confirmed the ALARM and OK emails in a separate test. Recording each result made it easier to check the report later.
