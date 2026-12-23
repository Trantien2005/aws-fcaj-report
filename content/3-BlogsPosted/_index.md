---
title: "Translated Blogs"
date: 2026-12-22
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

## [Blog 1 - AWS Storage Blog | Is Storing Everything on Amazon S3 Really Cheap?]({{< relref "/3-blogsposted/3.1-blog1" >}})

This post looks at ways to manage Amazon S3 storage costs as data grows. It compares storage classes, explains how Lifecycle rules can transition or expire data, and shows why retrieval fees, restore times, and access patterns should be considered alongside the per-GB storage price.

<div style="text-align: center; margin: 24px 0;">
  <img
    src="/aws-fcaj-report/images/3-Blogs/blog2-aws-study-group.png"
    alt="AWS Storage Blog article published in the AWS Study Group community"
    style="width: 70%; max-width: 100%; height: auto; display: block; margin: 0 auto;"
    loading="lazy"
  >

  <p>
    <em>Figure 3.1. The AWS Storage blog article shared with the AWS Study Group community.</em>
  </p>
</div>

<p>
  <strong>Article link:</strong>
  <a href="https://www.facebook.com/groups/awsstudygroupfcj/permalink/2368193963945562/?rdid=kQZm0cJYh2rNRpFW#" target="_blank" rel="noopener noreferrer">
    View the AWS Storage blog article on AWS Study Group
  </a>
</p>

## [Blog 2 - AWS Glue Job Bookmarks | When New Data Arrives, Do We Really Need to Reprocess the Entire Data Lake?]({{< relref "/3-blogsposted/3.2-blog2" >}})

<p>
  This article introduces <strong>AWS Glue Job Bookmarks</strong>,
  a mechanism for tracking data processing state and supporting
  <strong>Incremental ETL Pipelines</strong>.
  Instead of reading and reprocessing the entire dataset on every run,
  the system can identify and process new or modified data,
  helping reduc the processing workload and optimize computing resources.
</p>

<p>
  The article focuses on comparing <strong>Full Processing</strong>
  and <strong>Incremental Processing</strong>, examining how AWS Glue
  manages Job Bookmarks, combining processing approaches for data sources
  with different update frequencies, and analyzing limitations
  related to duplicate data, consistency, and the ability
  to reprocess historical data.
</p>

<p>
  Through this article, I gained a clearer understanding that Job Bookmarks help
  track data processing progress but do not automatically guarantee
  Exactly-once Processing. Therefore, Data Engineers need to combine
  additional mechanisms such as Deduplication, MERGE INTO, and
  Apache Iceberg to control output data.
</p>

<div style="text-align: center; margin: 24px 0;">
  <img
    src="/aws-fcaj-report/images/3-Blogs/blog1-aws-study-group.png"
    alt="AWS Glue Job Bookmarks article published in the AWS Study Group community"
    style="width: 70%; max-width: 100%; height: auto; display: block; margin: 0 auto;"
    loading="lazy"
  >

  <p>
    <em>Figure 3.2. The AWS Glue Job Bookmarks article shared with the AWS Study Group community.</em>
  </p>
</div>

<p>
  <strong>Article link:</strong>
  <a href="https://web.facebook.com/groups/awsstudygroupfcj/permalink/2371162653648693/?rdid=c0VWZr9fvxUgPJxe#" target="_blank" rel="noopener noreferrer">
    View the AWS Glue Job Bookmarks article on AWS Study Group
  </a>
</p>

## [Blog 3 - AWS Glue Data Quality | The Data Is on S3, but Is It Clean Enough to Use?]({{< relref "/3-blogsposted/3.3-blog3" >}})

<p>This blog introduces AWS Glue Data Quality for checking data quality using DQDL rules, combined with AWS Step Functions, Amazon EventBridge, AWS Lambda, and Amazon SNS for automated orchestration and alerts. It also analyzes how to build a Quality Gate and the limitations of validation rules in ensuring that data is reliable enough before it is used for analysis.</p>

</p>

<div style="text-align: center; margin: 24px 0;">
  <img
    src="/aws-fcaj-report/images/3-Blogs/blog3-aws-study-group.png"
    alt="AWS Glue Data Quality article published in the AWS Study Group community"
    style="width: 70%; max-width: 100%; height: auto; display: block; margin: 0 auto;"
    loading="lazy"
  >

  <p>
    <em>Figure 3.3. The AWS Glue Data Quality article shared with the AWS Study Group community.</em>
  </p>
</div>

<p>
  <strong>Article link:</strong>
  <a href="https://www.facebook.com/groups/awsstudygroupFCAJ/posts/2365986600832965?notif_id=1796882908691286&amp;notif_t=group_post_approved&amp;ref=notif"" target="_blank" rel="noopener noreferrer">
    View the AWS Glue Data Quality article on AWS Study Group
  </a>
</p>


