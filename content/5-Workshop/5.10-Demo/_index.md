---
title : "Demo"
date : 2026-12-24
weight : 10
chapter : false
pre : " <b> 5.10. </b> "
---

#### The live system

**Link:** [https://d24mmvmp0on6hb.cloudfront.net/](https://d24mmvmp0on6hb.cloudfront.net/)

The production stack `aqi-pipeline` was deployed in Sydney on 14 December 2026 for the live demo. The team plans to archive the report and video and agree on timing for [cleanup](../5.9-cleanup/) after the demo.

![Dashboard on CloudFront](/images/5-Workshop/5.4-Publish-and-load-data/dashboard.png)

#### AWS Console verification

Open the `WebsiteUrl` value in the **Outputs** tab of the `aqi-pipeline` stack to check the demo URL.

{{< console file="5.3-cfn-outputs.png" alt="The AWS CloudFormation Outputs tab shows the CloudFront dashboard WebsiteUrl." >}}

#### Demo script (about 3 minutes)

| Step | Action | What you should see |
|---|---|---|
| 1 | Open the CloudFront link | "Updated at …" is less than an hour old. The Lambda runs at minute 5 of every hour |
| 2 | Look at the page header | The background colour follows the AQI level of the selected province |
| 3 | Pick another province in the 34-province ranking | The whole page updates and the address gains `?location=` |
| 4 | Copy the address with `?location=` and open it in a new tab | The page opens on that province, so links can be shared |
| 5 | Scroll to the map | The Hoàng Sa and Trường Sa archipelagos are shown |
| 6 | Scroll to the history section and switch 24 hours / 3 days / 7 days | The chart library only loads when you scroll near this section |
| 7 | Open DevTools → Network and reload | Data comes from one `dashboard.json`; every request stays on the same domain (CSP `default-src 'self'`) |
| 8 | Open the About page | It explains the data source and the AQI scale |

#### Team demo video

A 5 minute, 12 second demo of the production stack was added to the team repository on 23 December 2026. [Watch the silent demo on Google Drive](https://drive.google.com/file/d/1bhYf30gYSYFySSt0-tzGt7GnEa_jGYs8/view)

{{% notice note %}}
The video shows my teammate's Sky design and the update that displays AQI readings first and loads charts on scroll.
{{% /notice %}}
