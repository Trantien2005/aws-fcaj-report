---
title: "Worklog Tuần 10"
date: 2026-12-20
weight: 10
chapter: false
pre: "<b>1.10. </b>"
---

## Mục tiêu tuần 10

- Thiết lập môi trường và các tài nguyên AWS phục vụ dự án.
- Cấu hình Amazon S3 để lưu trữ dữ liệu Raw, Curated và Reports.
- Xây dựng cơ chế tiếp nhận sự kiện với Amazon SQS và Dead-Letter Queue.
- Triển khai AWS Lambda ETL để kiểm tra, chuẩn hóa dữ liệu CSV sang Parquet.
- Sử dụng Amazon DynamoDB để quản lý batch và trạng thái xử lý.
- Chuẩn bị dữ liệu cho quá trình phân tích bằng AWS Glue và Athena.

### Công việc thực hiện trong tuần này:

| **Ngày** | **Nhiệm vụ** | **Ngày bắt đầu** | **Ngày hoàn thành** | **Tài liệu tham khảo** |
|:---:|---|:---:|:---:|---|
| 2 | • Chuẩn bị môi trường AWS và cấu hình IAM Roles.<br>• Tạo các S3 Bucket Raw, Curated và Reports.<br>• Tổ chức đường dẫn lưu trữ dữ liệu theo batch. | 07/12/2026 | 07/12/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)<br>[AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |
| 3 | • Cấu hình SQS Ingestion Queue và DLQ.<br>• Thiết lập S3 Event Notification.<br>• Tạo bảng DynamoDB quản lý trạng thái dataset và batch. | 08/12/2026 | 08/12/2026 | [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)<br>[Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 4 | • Triển khai Lambda ETL bằng Python.<br>• Kiểm tra schema và chuẩn hóa dữ liệu Artists, Tracks, Albums.<br>• Chuyển dữ liệu CSV sang Parquet và ghi vào S3 Curated. | 09/12/2026 | 09/12/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)<br>[Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 5 | • Kết nối Lambda ETL với SQS.<br>• Cập nhật trạng thái xử lý trong DynamoDB.<br>• Kiểm tra điều kiện hoàn tất ba dataset và cơ chế kích hoạt phân tích. | 10/12/2026 | 10/12/2026 | [Lambda with SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)<br>[Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 6 | • Thiết lập AWS Glue Data Catalog.<br>• Tạo database và schema cho các bảng Artists, Tracks, Albums.<br>• Chuẩn bị truy vấn SQL trên Amazon Athena và kiểm tra dữ liệu Parquet. | 11/12/2026 | 11/12/2026 | [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html)<br>[Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/what-is.html) |

### Kết quả đạt được tuần 10:

- **Xây dựng hệ thống lưu trữ**
  - Thiết lập ba khu vực lưu trữ Raw, Curated và Reports trên Amazon S3.
  - Tổ chức dữ liệu theo từng batch để thuận tiện quản lý và truy vấn.
- **Triển khai quy trình xử lý dữ liệu**
  - Xây dựng cơ chế tiếp nhận sự kiện thông qua Amazon SQS.
  - Triển khai Lambda ETL để kiểm tra, chuẩn hóa và chuyển đổi CSV sang Parquet.
- **Quản lý trạng thái**
  - Sử dụng DynamoDB để theo dõi trạng thái xử lý của từng dataset.
  - Thiết kế cơ chế chỉ kích hoạt phân tích khi dữ liệu trong cùng batch đã sẵn sàng.
- **Chuẩn bị hệ thống phân tích**
  - Thiết lập Glue Data Catalog và cấu trúc bảng dữ liệu.
  - Chuẩn bị nền tảng truy vấn SQL và thống kê Spotify bằng Athena.
