---
title: "5.5.3. Build SQL Queries and KPIs"
weight: 3
translationKey: "spotify-5-5-3"
---

{{< workshopstyle >}}

**Dashboard queries**

Use Amazon Athena to prepare the metrics and chart data shown in the dashboard. The screenshots below show the queries and results for each analysis:

**Total artists, tracks, and albums**

![](/aws-fcaj-report/images/workshop/image48.png)

**Top 10 artists by followers**

![](/aws-fcaj-report/images/workshop/image49.png)

**Tracks released by year**

![](/aws-fcaj-report/images/workshop/image50.png)

**Top 10 tracks**

![](/aws-fcaj-report/images/workshop/image51.png)

**Track popularity distribution**

![](/aws-fcaj-report/images/workshop/image52.png)

**Top 10 genres**

![](/aws-fcaj-report/images/workshop/image53.png)

**Average artist popularity by genre**

![](/aws-fcaj-report/images/workshop/image54.png)

**Albums released by year**

![](/aws-fcaj-report/images/workshop/image55.png)

**Track duration distribution**

![](/aws-fcaj-report/images/workshop/image56.png)

**Result**

Amazon Athena is configured with AWS Glue Data Catalog and an Amazon S3 Reports location for query results. The system can query Spotify data by batch and provide the foundation for aggregating KPIs and building analytics reports.

**Next step**

Continue to **[5.5.4. Deploy the Lambda Analytics Worker]({{< relref "/5-Workshop/5.5-build-the-analytics-system/5.5.4-deploy-lambda-analytics-worker" >}})**.
