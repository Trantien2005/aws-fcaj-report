---
title: "Week 8 Worklog"
date: 2026-12-20
weight: 8
chapter: false
pre: "<b>1.8. </b>"
---

## Week 8 Objectives

- Review the AWS FCJ workshop requirements and choose a suitable project topic.
- Explore Spotify data, define the analytics problem, and identify user groups.
- Refresh Data Analytics and serverless AWS concepts before designing the system.
- Identify core features, scope, expected outcomes, and a workshop implementation plan.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
|:---:|---|:---:|:---:|---|
| 2 | • Review workshop requirements and FCJ report expectations.<br>• Explore AWS project ideas for data processing and analytics.<br>• Select **Spotify Event-Driven Serverless Data Analytics & Insights on AWS**. | 23/11/2026 | 23/11/2026 | AWS Study Group |
| 3 | • Explore the Spotify Artists, Tracks, and Albums datasets.<br>• Review the CSV format, columns, and possible metrics.<br>• Identify metrics for the report and dashboard. | 24/11/2026 | 24/11/2026 | [Spotify datasets (Google Drive)](https://drive.google.com/drive/folders/1cE0sYoihx4lA3orwlVRQn3bkhSZqrI7s?usp=sharing)<br>[Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 4 | • Define Admin and Analyst roles and their sign-in, upload, and report needs.<br>• Outline use cases for creating a batch, uploading CSV files, checking status, and looking up data.<br>• Review user authentication and authorization principles. | 25/11/2026 | 25/11/2026 | [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)<br>[API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) |
| 5 | • Review event-driven and serverless architecture.<br>• Explore how S3, SQS, Lambda, and DynamoDB work together for data ingestion.<br>• Study using Glue and Athena to analyze normalized data. | 26/11/2026 | 26/11/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)<br>[Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 6 | • Consolidate requirements, workshop scope, and the proposed processing flow.<br>• List the AWS services, implementation tasks, and materials to prepare.<br>• Outline the detailed architecture design planned for the following week. | 27/11/2026 | 27/11/2026 | [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |

### Week 8 Achievements:

- **Selected the project and identified requirements**
  - Chose the Spotify Analytics project based on the AWS learning goals and the data analytics domain.
  - Identified CSV ingestion, batch organization, and report display requirements.
  - Outlined core features and the Admin/Analyst user groups.
- **Prepared technical knowledge**
  - Reviewed the roles of S3, SQS, Lambda, and DynamoDB in asynchronous processing.
  - Studied how Glue Data Catalog and Athena support analytics queries.
  - Identified the main components needed for the website and serverless backend.
- **Prepared the workshop plan**
  - Defined the scope, expected outcomes, and work areas.
  - Sketched the data flow and prepared for architecture design in Week 9.
  - Collected technical references and outlined the next implementation steps.
