---
title: "Worklog Tuần 8"
date: 2026-12-20
weight: 8
chapter: false
pre: "<b>1.8. </b>"
---

## Mục tiêu tuần 8

- Tìm hiểu yêu cầu thực hiện Workshop trong chương trình AWS FCJ và lựa chọn đề tài phù hợp.
- Khảo sát dữ liệu Spotify, xác định bài toán phân tích và các nhóm người dùng.
- Ôn tập các dịch vụ Data Analytics, Serverless đã học để chuẩn bị thiết kế hệ thống.
- Xác định các chức năng chính, phạm vi, kết quả mong đợi và kế hoạch triển khai Workshop.

### Công việc thực hiện trong tuần này:

| **Ngày** | **Nhiệm vụ** | **Ngày bắt đầu** | **Ngày hoàn thành** | **Tài liệu tham khảo** |
|:---:|---|:---:|:---:|---|
| 2 | • Tìm hiểu yêu cầu Workshop và cách trình bày báo cáo FCJ.<br>• Khảo sát các đề tài ứng dụng AWS trong xử lý, phân tích dữ liệu.<br>• Lựa chọn hướng thực hiện **Spotify Event-Driven Serverless Data Analytics & Insights on AWS**. | 23/11/2026 | 23/11/2026 | AWS Study Group |
| 3 | • Tìm hiểu dữ liệu Spotify gồm Artists, Tracks và Albums.<br>• Khảo sát định dạng CSV, các cột dữ liệu và khả năng thống kê.<br>• Xác định các chỉ số cần hiển thị trong báo cáo và Dashboard. | 24/11/2026 | 24/11/2026 | [Spotify datasets (Google Drive)](https://drive.google.com/drive/folders/1cE0sYoihx4lA3orwlVRQn3bkhSZqrI7s?usp=sharing)<br>[Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 4 | • Xác định vai trò Admin và Analyst, nhu cầu đăng nhập, upload và xem báo cáo.<br>• Phác thảo use case tạo batch, upload CSV, theo dõi trạng thái và tra cứu dữ liệu.<br>• Tìm hiểu nguyên tắc xác thực và phân quyền người dùng. | 25/11/2026 | 25/11/2026 | [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)<br>[API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) |
| 5 | • Ôn tập kiến trúc Event-Driven và Serverless.<br>• Khảo sát cách phối hợp S3, SQS, Lambda, DynamoDB trong tiếp nhận dữ liệu.<br>• Tìm hiểu hướng sử dụng Glue và Athena để phân tích dữ liệu đã chuẩn hóa. | 26/11/2026 | 26/11/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)<br>[Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 6 | • Tổng hợp yêu cầu, giới hạn phạm vi Workshop và dự kiến luồng xử lý chính.<br>• Lập danh sách dịch vụ AWS, nhiệm vụ triển khai và tài liệu cần chuẩn bị.<br>• Phác thảo kế hoạch thiết kế kiến trúc chi tiết cho tuần tiếp theo. | 27/11/2026 | 27/11/2026 | [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |

### Kết quả đạt được tuần 8:

- **Lựa chọn đề tài và xác định yêu cầu**
  - Lựa chọn đề tài Spotify Analytics theo định hướng học tập AWS và lĩnh vực phân tích dữ liệu.
  - Xác định nhu cầu tiếp nhận dữ liệu CSV, tổ chức theo batch và hiển thị báo cáo.
  - Phác thảo chức năng chính và nhóm người dùng Admin/Analyst.
- **Chuẩn bị kiến thức kỹ thuật**
  - Ôn tập vai trò của S3, SQS, Lambda và DynamoDB trong kiến trúc xử lý bất đồng bộ.
  - Tìm hiểu cách Glue Data Catalog và Athena hỗ trợ truy vấn dữ liệu phân tích.
  - Xác định các thành phần cơ bản cần có trong Website và Backend Serverless.
- **Chuẩn bị kế hoạch Workshop**
  - Xác định phạm vi, kết quả kỳ vọng và các nhóm công việc cần triển khai.
  - Phác thảo luồng dữ liệu và chuẩn bị cho việc thiết kế kiến trúc ở tuần 9.
  - Tổng hợp tài liệu kỹ thuật và định hướng các bước thực hiện tiếp theo.
