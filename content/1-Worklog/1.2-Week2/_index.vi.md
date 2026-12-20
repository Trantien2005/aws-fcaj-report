---
title: "Worklog Tuần 2"
date: 2026-10-05
weight: 2
chapter: false
pre: "<b>1.2. </b>"
---



## Mục tiêu tuần 2

- Tìm hiểu các dịch vụ tính toán trên AWS, tập trung vào Amazon EC2 và Amazon Lightsail
- Tìm hiểu cơ chế quản lý quyền truy cập tài nguyên AWS thông qua IAM Role.
- Nắm được kiến thức về các dịch vụ lưu trữ Amazon EBS và Amazon S3.
- Tìm hiểu dịch vụ cơ sở dữ liệu quan hệ Amazon RDS và cách kết nối với ứng dụng.
- Nghiên cứu AWS Transit Gateway và phương pháp quản lý kết nối tập trung giữa nhiều VPC.

### Công việc thực hiện trong tuần này:

| **Ngày** | **Nhiệm vụ** | **Ngày bắt đầu** | **Ngày hoàn thành** | **Tài liệu tham khảo** |
|:---:|---|:---:|:---:|---|
| 2 | • Nghiên cứu EC2 Instance, AMI, Key Pair, User Data và EBS. <br> • Khởi tạo EC2, kết nối SSH và triển khai website đơn giản. <br> • Tìm hiểu lựa chọn loại máy và cấu hình lưu trữ phù hợp. | 12/10/2026 | 12/10/2026 | <https://000006.awsfcaj.com/> |
| 3 | • Tìm hiểu Bucket, Object, Storage Class, Versioning trên S3. <br> • Tạo Bucket, upload dữ liệu và cấu hình quyền truy cập. <br> • Thực hành Static Website Hosting trên Amazon S3. | 13/10/2026 | 13/10/2026 | <https://000057.awsfcaj.com/> |
| 4 | • Tìm hiểu Amazon RDS, DB Instance, DB Subnet Group và bảo mật. <br> • Khởi tạo cơ sở dữ liệu, cấu hình Security Group. <br> • Kiểm tra kết nối EC2 – RDS, tìm hiểu sao lưu và khôi phục. | 14/10/2026 | 14/10/2026 | <https://000005.awsfcaj.com/> |
| 5 | • Tìm hiểu Amazon Lightsail và cách triển khai website. <br> • So sánh Lightsail với EC2 về quản lý, khả năng mở rộng và chi phí. <br> • Kiểm tra tài nguyên được tạo và chi phí sử dụng. | 15/10/2026 | 15/10/2026 | <https://000045.awsfcaj.com/> |
| 6 | • Tìm hiểu Transit Gateway Attachment và Transit Gateway Route Table. <br> • So sánh VPC Peering với AWS Transit Gateway. <br> • Phác thảo sơ đồ kết nối và quản lý mạng Multi-VPC. | 16/10/2026 | 16/10/2026 | <https://000020.awsfcaj.com/> |

### Kết quả đạt được tuần 2:

- **Dịch vụ tính toán và triển khai ứng dụng**

  - Hiểu EC2 Instance, AMI, Key Pair, User Data, Instance Metadata và cách kết nối SSH.
  - Nắm được vai trò của Amazon EBS, các lựa chọn ổ đĩa và cách gắn lưu trữ cho máy ảo.
  - Tìm hiểu triển khai ứng dụng web trên EC2 và Lightsail; so sánh khả năng quản lý, quy mô và chi phí.

- **Lưu trữ dữ liệu với Amazon S3**

  - Hiểu S3 Bucket, Object, Storage Class, Versioning và cơ chế phân quyền truy cập.
  - Nắm quy trình tạo Bucket, tải tệp, tổ chức dữ liệu và cấu hình Static Website Hosting.
  - Phân biệt mục đích sử dụng của S3 với EBS trong lưu trữ đối tượng và lưu trữ khối.

- **Cơ sở dữ liệu và kết nối mạng mở rộng**

  - Hiểu các thành phần cơ bản của Amazon RDS như DB Instance, DB Subnet Group và Security Group.
  - Tìm hiểu cách tạo RDS, kết nối từ EC2, quản lý sao lưu và khôi phục dữ liệu.
  - Hiểu vai trò AWS Transit Gateway, Attachment và Route Table; so sánh mô hình kết nối tập trung với VPC Peering.
