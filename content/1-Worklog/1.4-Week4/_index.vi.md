---
title: "Worklog Tuần 4"
date: 2026-12-20
weight: 4
chapter: false
pre: "<b>1.4. </b>"
---



## Mục tiêu tuần 4

- Tìm hiểu các giải pháp sao lưu, khôi phục và bảo vệ dữ liệu trên AWS.
- Tìm hiểu các dịch vụ lưu trữ hỗ trợ kết nối giữa môi trường tại chỗ và môi trường đám mây.
- Nắm được cơ chế quản lý danh tính tập trung và giới hạn quyền truy cập tài nguyên AWS.
- Tìm hiểu các dịch vụ giám sát bảo mật, bảo vệ ứng dụng web và mã hóa dữ liệu.

### Công việc thực hiện trong tuần này:

| **Ngày** | **Nhiệm vụ** | **Ngày bắt đầu** | **Ngày hoàn thành** | **Tài liệu tham khảo** |
|:---:|---|:---:|:---:|---|
| 2 | • Tìm hiểu AWS Backup, Backup Plan, Backup Vault, Recovery Point. <br> • Khảo sát sao lưu EC2/EBS và chính sách lưu giữ dữ liệu. <br> • Tìm hiểu quy trình khôi phục tài nguyên từ bản sao lưu. | 26/10/2026 | 26/10/2026 | <https://000013.awsfcaj.com/> |
| 3 | • Tìm hiểu AWS Storage Gateway và kết nối File Gateway đến S3. <br> • Khảo sát Amazon FSx for Windows File Server. <br> • So sánh Storage Gateway và FSx theo nhu cầu sử dụng. | 27/10/2026 | 27/10/2026 | <https://000024.awsfcaj.com/> |
| 4 | • Tìm hiểu IAM Identity Center và cơ chế Single Sign-On. <br> • Quản lý User, Group và Permission Set. <br> • Khảo sát IAM Permission Boundary và giới hạn chuyển đổi Role. | 28/10/2026 | 28/10/2026 | <https://000012.awsfcaj.com/><br><https://000030.awsfcaj.com/> |
| 5 | • Tìm hiểu AWS Security Hub và cảnh báo bảo mật. <br> • Khảo sát AWS WAF, Web ACL và các Rule bảo vệ website. <br> • Tổng hợp phương pháp đánh giá và kiểm soát truy cập ứng dụng. | 29/10/2026 | 29/10/2026 | <https://000018.awsfcaj.com/><br><https://000026.awsfcaj.com/> |
| 6 | • Tìm hiểu AWS KMS và chính sách quản lý khóa mã hóa. <br> • Khảo sát việc tạo và cấu hình khóa KMS. <br> • Tìm hiểu mã hóa dữ liệu S3 và EBS bằng AWS KMS. | 30/10/2026 | 30/10/2026 | <https://000033.awsfcaj.com/> |

### Kết quả đạt được tuần 4:

- **Sao lưu, khôi phục và lưu trữ Hybrid**

  - Hiểu AWS Backup, Backup Plan, Backup Vault, Recovery Point và chính sách lưu giữ bản sao lưu.
  - Tìm hiểu quy trình sao lưu, khôi phục dữ liệu của EC2 và EBS.
  - Nắm vai trò AWS Storage Gateway, File Gateway và Amazon FSx khi kết nối lưu trữ tại chỗ với AWS.

- **Quản lý danh tính và giới hạn quyền truy cập**

  - Hiểu cơ chế Single Sign-On và quản lý tập trung người dùng, nhóm, Permission Set bằng IAM Identity Center.
  - Nắm ý nghĩa IAM Permission Boundary và cách giới hạn phạm vi quyền của một danh tính.
  - Nhận thức việc kiểm soát chuyển đổi IAM Role nhằm giảm rủi ro cấp quyền vượt mức.

- **Giám sát, bảo vệ và mã hóa dữ liệu**

  - Hiểu mục đích AWS Security Hub trong tập hợp phát hiện, đánh giá trạng thái bảo mật.
  - Tìm hiểu AWS WAF, Web ACL và Rule nhằm lọc lưu lượng truy cập ứng dụng web.
  - Nắm nguyên lý AWS KMS, khóa mã hóa và cách bảo vệ dữ liệu trên Amazon S3, Amazon EBS.
