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
The production stack serves the demo. The team plans to archive the report and video and agree when to clean up after the demo. The production `DELETE_COMPLETE` evidence will be added after cleanup.
{{% /notice %}}

Check by hand afterwards: no `aqi-pipeline` stack in CloudFormation, no buckets in S3, no distribution in CloudFront, no `aqi-pipeline-*` alarms or `aqi-pipeline-ops` dashboard in CloudWatch. If you are done with SAM, delete the `aws-sam-cli-managed-default` stack too. After 24–48 hours, open **Billing → Bills** to confirm nothing is still being charged.

#### Check on the AWS Console

Region **Asia Pacific (Sydney)**. Screenshots from the team AWS account, Account ID masked.

1. **CloudFormation → Stacks**, **Deleted** filter: the QA stack in `DELETE_COMPLETE`.

{{< console file="5.9-cfn-deleted.png" alt="CloudFormation with the Deleted filter shows the aqi-pipeline-qa stack in DELETE_COMPLETE" >}}

2. After the team cleans up production following the demo, use the same screen: the production stack `aqi-pipeline` in `DELETE_COMPLETE`.

{{< console file="5.9-cfn-deleted-prod.png" alt="Production stack aqi-pipeline deleted" >}}


#### Results

+ **218/218 hourly slots** (14–23 Dec 2026) for 34 locations, none incomplete.
+ 3,060 history partitions; 7 Athena queries under the 10 MB cap.
+ 20 test cases; one failed first, was diagnosed, fixed and re-verified.
+ Real first-week cost USD 0.065 before credits.

#### Limitations

+ CAMS model data, not station measurements; one representative coordinate per province.
+ Raw data is JSON Lines; 90-day queries over 34 locations must be split to stay under 10 MB.
+ The dashboard uses the default CloudFront domain.

#### Next steps

+ Convert raw data to **Parquet** to cut Athena scans and remove the splitting.
+ Add real station measurements (OpenAQ) to compare with the model.
+ Alert end users through Telegram or Zalo, not only the operator.
+ A custom domain with Route 53 and ACM.

#### What I learned

For me, deploying was only the first step. Most of the effort went into **proving** that each part worked: SNS emails had to be confirmed, alarms tested by really stopping the data source, cost checked in Cost Explorer, and the QA stack deleted down to `DELETE_COMPLETE`. Recording evidence while working made writing the Workshop much faster at the end.
