---
title: "Worklog Tuần 3"
date: 2026-12-20
weight: 3
chapter: false
pre: "<b>1.3. </b>"
---



## Mục tiêu tuần 3

- Tìm hiểu cơ chế tự động mở rộng tài nguyên và cân bằng tải trên AWS.
- Nắm được cách giám sát tài nguyên và hiệu suất hệ thống thông qua Amazon CloudWatch.
- Tìm hiểu và triển khai kiến trúc ứng dụng web có tính sẵn sàng cao.
- Tìm hiểu các phương pháp di chuyển máy ảo và cơ sở dữ liệu từ môi trường hiện tại lên AWS.

### Công việc thực hiện trong tuần này:

| **Ngày** | **Nhiệm vụ** | **Ngày bắt đầu** | **Ngày hoàn thành** | **Tài liệu tham khảo** |
|:---:|---|:---:|:---:|---|
| 2 | • Tìm hiểu EC2 Auto Scaling, Launch Template, Auto Scaling Group. <br> • Cấu hình số lượng Instance, Scaling Policy. <br> • Khảo sát và kiểm tra cơ chế tự động mở rộng tài nguyên. | 19/10/2026 | 19/10/2026 | <https://000006.awsfcaj.com/> |
| 3 | • Tìm hiểu CloudWatch Metrics, Logs, Alarms và Dashboard. <br> • Theo dõi hoạt động EC2 và tạo cảnh báo mức sử dụng CPU. <br> • Khảo sát tích hợp CloudWatch với Auto Scaling. | 20/10/2026 | 20/10/2026 | <https://000008.awsfcaj.com/> |
| 4 | • Tìm hiểu Elastic Load Balancing và tính sẵn sàng cao. <br> • Cấu hình Application Load Balancer, Target Group và Auto Scaling. <br> • Kiểm tra phân phối lưu lượng giữa các Availability Zone. <br> • Kiểm thử khả năng phân phối lưu lượng và duy trì hoạt động của hệ thống. | 21/10/2026 | 21/10/2026 | <https://000021.awsfcaj.com/> |
| 5 | • Tìm hiểu AWS VM Import/Export và các định dạng máy ảo. <br> • Nghiên cứu quy trình đưa máy ảo vào AWS dưới dạng AMI. <br> • Khảo sát cách khởi tạo EC2 từ AMI được nhập. | 22/10/2026 | 22/10/2026 | <https://000014.awsfcaj.com/> |
| 6 | • Tìm hiểu AWS DMS, AWS SCT và các kiểu di chuyển cơ sở dữ liệu. <br> • Khảo sát Source/Target Endpoint và Migration Task. <br> • Tìm hiểu cách kiểm tra tính toàn vẹn dữ liệu sau di chuyển. | 23/10/2026 | 23/10/2026 | <https://000043.awsfcaj.com/> |

### Kết quả đạt được tuần 3:

- **Mở rộng và đảm bảo tính sẵn sàng cao**

  - Nắm nguyên lý EC2 Auto Scaling, Launch Template, Auto Scaling Group và Scaling Policy.
  - Hiểu cách cấu hình số lượng Instance tối thiểu, tối đa và mong muốn phù hợp lưu lượng.
  - Tìm hiểu ELB/Application Load Balancer, Target Group và kiến trúc nhiều Availability Zone nhằm tăng tính sẵn sàng.

- **Giám sát hiệu suất hệ thống**

  - Hiểu chức năng CloudWatch Metrics, Logs, Alarms và Dashboard.
  - Biết cách theo dõi chỉ số EC2, nghiên cứu ngưỡng cảnh báo CPU và phối hợp CloudWatch với Auto Scaling.
  - Nhận thức vai trò kiểm thử phân phối lưu lượng, giám sát và phát hiện bất thường trong vận hành.

- **Di chuyển máy ảo và cơ sở dữ liệu**

  - Hiểu mục đích của VM Import/Export, định dạng máy ảo được hỗ trợ và quy trình nhập máy ảo thành AMI.
  - Phân biệt dịch vụ AWS DMS và AWS Schema Conversion Tool (SCT).
  - Nắm quy trình thiết lập Source/Target Endpoint, Migration Task và kiểm tra dữ liệu sau di chuyển.
