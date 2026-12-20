---
title: "Week 11 Worklog"
date: 2026-12-14
weight: 11
chapter: false
pre: "<b>1.11. </b>"
---

## Week 11 Objectives

- Complete the analytics workflow with Amazon Athena.
- Build a Lambda Analytics Worker to aggregate and store reports.
- Deploy Lambda backend functions and integrate Amazon API Gateway.
- Configure Amazon Cognito authentication and Admin/Analyst authorization.
- Develop a React dashboard to visualize analytics results.
- Connect the website to the backend and deploy it on AWS Amplify.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
|:---:|---|:---:|:---:|---|
| 2 | • Complete SQL queries in Amazon Athena.<br>• Deploy a Lambda Analytics Worker to process analytics requests.<br>• Aggregate KPIs and write JSON reports to S3 Reports. | 14/12/2026 | 14/12/2026 | [Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)<br>[AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 3 | • Configure an Amazon Cognito User Pool and Admin/Analyst groups.<br>• Deploy Lambda backend functions for uploads, reports, and queries.<br>• Set up an API Gateway HTTP API and JWT Authorizer. | 15/12/2026 | 15/12/2026 | [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)<br>[API Gateway HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html) |
| 4 | • Build the React dashboard.<br>• Integrate sign-in, CSV upload, and batch tracking.<br>• Display KPIs and charts with Chart.js. | 16/12/2026 | 16/12/2026 | [React](https://react.dev/learn)<br>[Chart.js](https://www.chartjs.org/docs/latest/) |
| 5 | • Connect the React website to API Gateway.<br>• Integrate the Reports API and Query API.<br>• Test data flow from the backend to the dashboard and batch-level access control. | 17/12/2026 | 17/12/2026 | [API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)<br>[Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) |
| 6 | • Push the source code to GitHub.<br>• Connect the repository to AWS Amplify and deploy the website.<br>• Test sign-in, API calls, KPI display, and CloudWatch error monitoring. | 18/12/2026 | 18/12/2026 | [Spotify Analytics on GitHub](https://github.com/Trantien2005/spotify-analytics-aw)<br>[AWS Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html) |

### Week 11 Achievements:

- **Analytics and reporting**
  - Used Amazon Athena to query normalized Spotify data.
  - Built KPI aggregation and JSON report output.
- **Backend and access control**
  - Integrated Amazon Cognito, API Gateway, and Lambda backend functions.
  - Set up uploads, data lookup, report delivery, and access checks.
- **Website development**
  - Built a React dashboard for working with Spotify data.
  - Visualized Artists, Tracks, and Albums metrics with charts.
- **Integration and deployment**
  - Connected the frontend to the API system.
  - Pushed code to GitHub and deployed the website with AWS Amplify.
  - Tested the system's main features.
