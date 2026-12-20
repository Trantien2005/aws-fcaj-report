---
title: "Week 9 Worklog"
date: 2026-11-30
weight: 9
chapter: false
pre: "<b>1.9. </b>"
---

## Week 9 Objectives

- Analyze the Spotify Data Analytics problem, requirements, and implementation scope.
- Learn about serverless and event-driven architectures on AWS.
- Identify AWS services for data storage, processing, analytics, and visualization.
- Design a batch-based workflow for processing CSV data.
- Complete the overall architecture diagram and outline cost controls.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
|:---:|---|:---:|:---:|---|
| 2 | • Analyze the requirements and objectives for the Spotify Data Analytics project.<br>• Review the Artists, Tracks, and Albums data structures.<br>• Identify core website features and Admin/Analyst roles. | 30/11/2026 | 30/11/2026 | [Spotify project brief](https://drive.google.com/file/d/1vLhFoF1GO_hSHAl0qFPuyO3GCQpDPn1k/view?usp=sharing) |
| 3 | • Learn about serverless and event-driven architectures.<br>• Study Amazon S3, SQS, Lambda, and DynamoDB.<br>• Define the asynchronous data ingestion and processing flow. | 01/12/2026 | 01/12/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)<br>[Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 4 | • Design the CSV-to-Parquet processing workflow.<br>• Study AWS Glue Data Catalog and Amazon Athena.<br>• Define the Raw, Curated, and Reports areas in Amazon S3. | 02/12/2026 | 02/12/2026 | [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html)<br>[Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/what-is.html) |
| 5 | • Create the overall architecture diagram.<br>• Design the Frontend, API, Data Processing, and Analytics layers.<br>• Study integrating AWS Amplify, Cognito, and API Gateway. | 03/12/2026 | 03/12/2026 | [AWS Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html)<br>[Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) |
| 6 | • Review and refine the system architecture.<br>• Define authentication, authorization, and monitoring.<br>• Assess the selected services and plan for a USD 200 budget. | 04/12/2026 | 04/12/2026 | [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)<br>[AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |

### Week 9 Achievements:

- **Analyzed system requirements**
  - Defined the problem of managing and analyzing Spotify data from CSV files.
  - Identified upload, batch management, data lookup, and dashboard features.
- **Designed the AWS architecture**
  - Developed an overall serverless, event-driven architecture.
  - Defined the roles of Amazon S3, SQS, Lambda, DynamoDB, Glue, and Athena.
- **Designed the data processing flow**
  - Outlined the flow: CSV → S3 Raw → SQS → Lambda ETL → S3 Curated → Athena → Reports.
  - Separated components by function to support scalability and system management.
- **Reviewed security and cost**
  - Defined Admin/Analyst access control.
  - Identified monitoring needs and a target hands-on budget of USD 200.
