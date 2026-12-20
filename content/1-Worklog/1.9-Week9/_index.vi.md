---
title: "Worklog Tuần 9"
date: 2026-11-30
weight: 9
chapter: false
pre: "<b>1.9. </b>"
---

## Mục tiêu tuần 9

- Phân tích bài toán, yêu cầu và phạm vi triển khai đề tài Spotify Data Analytics.
- Tìm hiểu kiến trúc Serverless và Event-Driven trên AWS.
- Xác định các dịch vụ AWS phục vụ lưu trữ, xử lý, phân tích và trực quan hóa dữ liệu.
- Thiết kế quy trình xử lý dữ liệu CSV theo từng batch.
- Hoàn thiện sơ đồ kiến trúc tổng thể và định hướng kiểm soát chi phí.

### Công việc thực hiện trong tuần này:

| **Ngày** | **Nhiệm vụ** | **Ngày bắt đầu** | **Ngày hoàn thành** | **Tài liệu tham khảo** |
|:---:|---|:---:|:---:|---|
| 2 | • Phân tích yêu cầu và xác định mục tiêu đề tài Spotify Data Analytics.<br>• Tìm hiểu cấu trúc dữ liệu Artists, Tracks và Albums.<br>• Xác định chức năng chính của Website và vai trò Admin/Analyst. | 30/11/2026 | 30/11/2026 | [Spotify project brief](https://drive.google.com/file/d/1vLhFoF1GO_hSHAl0qFPuyO3GCQpDPn1k/view?usp=sharing) |
| 3 | • Tìm hiểu kiến trúc Serverless và Event-Driven.<br>• Nghiên cứu Amazon S3, SQS, Lambda và DynamoDB.<br>• Xác định luồng tiếp nhận và xử lý dữ liệu bất đồng bộ. | 01/12/2026 | 01/12/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)<br>[Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 4 | • Thiết kế quy trình xử lý CSV sang Parquet.<br>• Tìm hiểu AWS Glue Data Catalog và Amazon Athena.<br>• Xác định cấu trúc Raw, Curated và Reports trên Amazon S3. | 02/12/2026 | 02/12/2026 | [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html)<br>[Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/what-is.html) |
| 5 | • Xây dựng sơ đồ kiến trúc tổng thể.<br>• Thiết kế các lớp Frontend, API, Data Processing và Analytics.<br>• Tìm hiểu tích hợp AWS Amplify, Cognito và API Gateway. | 03/12/2026 | 03/12/2026 | [AWS Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html)<br>[Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) |
| 6 | • Rà soát và điều chỉnh kiến trúc hệ thống.<br>• Xác định cơ chế xác thực, phân quyền và giám sát.<br>• Đánh giá dịch vụ sử dụng và định hướng ngân sách 200 USD. | 04/12/2026 | 04/12/2026 | [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)<br>[AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |

### Kết quả đạt được tuần 9:

- **Phân tích yêu cầu hệ thống**
  - Xác định bài toán quản lý và phân tích dữ liệu Spotify từ các tệp CSV.
  - Xác định chức năng upload, quản lý batch, tra cứu dữ liệu và hiển thị Dashboard.
- **Thiết kế kiến trúc AWS**
  - Xây dựng kiến trúc tổng thể theo mô hình Serverless và Event-Driven.
  - Xác định vai trò của Amazon S3, SQS, Lambda, DynamoDB, Glue và Athena.
- **Thiết kế quy trình xử lý dữ liệu**
  - Phác thảo luồng CSV → S3 Raw → SQS → Lambda ETL → S3 Curated → Athena → Reports.
  - Phân chia thành phần theo chức năng để hỗ trợ mở rộng và quản lý hệ thống.
- **Bảo mật và chi phí**
  - Xác định cơ chế phân quyền Admin/Analyst.
  - Định hướng giám sát và ngân sách thực hành 200 USD.
