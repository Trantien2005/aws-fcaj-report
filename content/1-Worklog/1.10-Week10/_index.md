---
title: "Week 10 Worklog"
date: 2026-12-20
weight: 10
chapter: false
pre: "<b>1.10. </b>"
---

## Week 10 Objectives

- Set up the AWS environment and resources for the project.
- Configure Amazon S3 for Raw, Curated, and Reports data.
- Build event ingestion with Amazon SQS and dead-letter queues.
- Deploy AWS Lambda ETL to validate and convert CSV data to Parquet.
- Use Amazon DynamoDB to manage batches and processing status.
- Prepare data for analytics with AWS Glue and Athena.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
|:---:|---|:---:|:---:|---|
| 2 | • Prepare the AWS environment and configure IAM Roles.<br>• Create the Raw, Curated, and Reports S3 buckets.<br>• Organize data storage paths by batch. | 07/12/2026 | 07/12/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)<br>[AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |
| 3 | • Configure the SQS Ingestion Queue and DLQ.<br>• Set up S3 Event Notifications.<br>• Create a DynamoDB table to track dataset and batch status. | 08/12/2026 | 08/12/2026 | [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)<br>[Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 4 | • Deploy Lambda ETL with Python.<br>• Validate schemas and normalize Artists, Tracks, and Albums data.<br>• Convert CSV data to Parquet and write it to S3 Curated. | 09/12/2026 | 09/12/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)<br>[Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 5 | • Connect Lambda ETL to SQS.<br>• Update processing status in DynamoDB.<br>• Check the three-dataset completion condition and analytics trigger. | 10/12/2026 | 10/12/2026 | [Lambda with SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)<br>[Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 6 | • Set up AWS Glue Data Catalog.<br>• Create a database and schemas for Artists, Tracks, and Albums.<br>• Prepare Athena SQL queries and inspect Parquet data. | 11/12/2026 | 11/12/2026 | [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html)<br>[Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/what-is.html) |

### Week 10 Achievements:

- **Built the storage system**
  - Set up Raw, Curated, and Reports storage areas in Amazon S3.
  - Organized data by batch to support management and queries.
- **Deployed the data processing pipeline**
  - Built event ingestion with Amazon SQS.
  - Deployed Lambda ETL to validate, normalize, and convert CSV data to Parquet.
- **Managed processing status**
  - Used DynamoDB to track the processing status of each dataset.
  - Designed the analytics trigger to run only after all datasets in the same batch are ready.
- **Prepared the analytics system**
  - Set up Glue Data Catalog and the data table structure.
  - Prepared for Spotify SQL queries and statistics with Athena.
