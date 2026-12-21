---
title: "Worklog Tuần 11"
date: 2026-12-20
weight: 11
chapter: false
pre: "<b>1.11. </b>"
---

## Mục tiêu tuần 11

- Hoàn thiện quy trình phân tích dữ liệu bằng Amazon Athena.
- Xây dựng Lambda Analytics Worker để tổng hợp và lưu báo cáo.
- Triển khai các Lambda Backend và tích hợp Amazon API Gateway.
- Cấu hình Amazon Cognito để xác thực và phân quyền Admin/Analyst.
- Phát triển React Dashboard và trực quan hóa kết quả phân tích.
- Kết nối Website với Backend và triển khai trên AWS Amplify.

### Công việc thực hiện trong tuần này:

| **Ngày** | **Nhiệm vụ** | **Ngày bắt đầu** | **Ngày hoàn thành** | **Tài liệu tham khảo** |
|:---:|---|:---:|:---:|---|
| 2 | • Hoàn thiện các truy vấn SQL trên Amazon Athena.<br>• Triển khai Lambda Analytics Worker xử lý yêu cầu phân tích.<br>• Tổng hợp KPI và xuất báo cáo JSON vào S3 Reports. | 14/12/2026 | 14/12/2026 | [Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)<br>[AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 3 | • Cấu hình Amazon Cognito User Pool và nhóm Admin/Analyst.<br>• Triển khai Lambda Backend phục vụ upload, reports và query.<br>• Thiết lập API Gateway HTTP API và JWT Authorizer. | 15/12/2026 | 15/12/2026 | [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)<br>[API Gateway HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html) |
| 4 | • Xây dựng giao diện React Dashboard.<br>• Tích hợp chức năng đăng nhập, upload CSV và theo dõi batch.<br>• Hiển thị KPI và biểu đồ với Chart.js. | 16/12/2026 | 16/12/2026 | [React](https://react.dev/learn)<br>[Chart.js](https://www.chartjs.org/docs/latest/) |
| 5 | • Kết nối React Website với API Gateway.<br>• Tích hợp Reports API và Query API.<br>• Kiểm tra luồng dữ liệu từ Backend đến Dashboard và quyền truy cập theo batch. | 17/12/2026 | 17/12/2026 | [API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)<br>[Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) |
| 6 | • Đưa mã nguồn lên GitHub.<br>• Kết nối repository với AWS Amplify để triển khai Website.<br>• Kiểm thử đăng nhập, gọi API, hiển thị KPI và theo dõi lỗi qua CloudWatch. | 18/12/2026 | 18/12/2026 | [Spotify Analytics on GitHub](https://github.com/Trantien2005/spotify-analytics-aw)<br>[AWS Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html) |

### Kết quả đạt được tuần 11:

- **Phân tích và báo cáo dữ liệu**
  - Sử dụng Amazon Athena để truy vấn dữ liệu Spotify đã chuẩn hóa.
  - Xây dựng cơ chế tổng hợp KPI và lưu báo cáo dưới dạng JSON.
- **Xây dựng Backend và phân quyền**
  - Tích hợp Amazon Cognito, API Gateway và Lambda Backend.
  - Thiết lập chức năng upload, tra cứu, cung cấp báo cáo và kiểm soát quyền truy cập.
- **Phát triển giao diện Website**
  - Xây dựng React Dashboard hỗ trợ thao tác với dữ liệu Spotify.
  - Trực quan hóa các chỉ số Artists, Tracks và Albums bằng biểu đồ.
- **Tích hợp và triển khai**
  - Kết nối Frontend với hệ thống API.
  - Đưa mã nguồn lên GitHub và triển khai Website bằng AWS Amplify.
  - Kiểm tra các chức năng chính của hệ thống.
