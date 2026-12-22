---
title: "Các bài blog"
date: 2026-12-22
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

## [Blog 1 - AWS Storage Blog | Lưu mọi thứ trên Amazon S3 có thực sự rẻ?]({{< relref "/3-blogsposted/3.1-blog1" >}})

Bài viết tìm hiểu cách quản lý chi phí lưu trữ Amazon S3 khi dữ liệu ngày càng tăng. Nội dung so sánh các Storage Class, trình bày cách dùng Lifecycle Rules để chuyển lớp hoặc xóa dữ liệu, đồng thời giải thích vì sao cần cân nhắc phí truy xuất, thời gian khôi phục và tần suất truy cập thay vì chỉ nhìn vào giá lưu trữ trên mỗi GB.

## [Blog 2 - AWS Glue Job Bookmarks | Khi dữ liệu mới xuất hiện, có cần xử lý lại toàn bộ Data Lake?]({{< relref "/3-blogsposted/3.2-blog2" >}})

<p>
  Bài viết giới thiệu cơ chế <strong>AWS Glue Job Bookmarks</strong>,
  giúp theo dõi trạng thái xử lý dữ liệu và hỗ trợ xây dựng
  <strong>Incremental ETL Pipeline</strong>.
  Thay vì đọc và xử lý lại toàn bộ dữ liệu trong mỗi lần chạy,
  hệ thống có thể xác định và xử lý phần dữ liệu mới hoặc đã thay đổi,
  góp phần giảm khối lượng xử lý và tối ưu tài nguyên tính toán.
</p>

<p>
  Nội dung bài viết tập trung so sánh <strong>Full Processing</strong>
  và <strong>Incremental Processing</strong>, tìm hiểu cách AWS Glue
  quản lý Job Bookmarks, kết hợp các phương pháp xử lý dữ liệu
  có tần suất cập nhật khác nhau và phân tích những giới hạn
  liên quan đến dữ liệu trùng lặp, tính nhất quán và khả năng
  xử lý lại dữ liệu lịch sử.
</p>

<p>
  Qua bài viết, mình hiểu rõ hơn rằng Job Bookmarks hỗ trợ
  theo dõi tiến độ xử lý dữ liệu nhưng không tự động đảm bảo
  Exactly-once Processing. Vì vậy, Data Engineer cần kết hợp
  thêm các cơ chế như Deduplication, MERGE INTO và
  Apache Iceberg để kiểm soát dữ liệu đầu ra.
</p>

<div style="text-align: center; margin: 24px 0;">
  <img
    src="/aws-fcaj-report/images/3-Blogs/blog1-aws-study-group.png"
    alt="Bài viết AWS Glue Job Bookmarks được đăng trên cộng đồng AWS Study Group"
    style="width: 70%; max-width: 100%; height: auto; display: block; margin: 0 auto;"
    loading="lazy"
  >

  <p>
    <em>Hình. Bài viết AWS Glue Job Bookmarks được chia sẻ trên cộng đồng AWS Study Group.</em>
  </p>
</div>

<p>
  <strong>Liên kết bài viết:</strong>
  <a href="https://web.facebook.com/groups/awsstudygroupfcj/permalink/2371162653648693/?rdid=c0VWZr9fvxUgPJxe#" target="_blank" rel="noopener noreferrer">
    Xem bài viết AWS Glue Job Bookmarks trên AWS Study Group
  </a>
</p>


## [Blog 3 - AWS Glue Data Quality | Dữ liệu đã lên S3, nhưng liệu có đủ sạch để dùng?]({{< relref "/3-blogsposted/3.3-blog3" >}})

<p>Blog này giới thiệu cách sử dụng AWS Glue Data Quality để kiểm tra chất lượng dữ liệu bằng các quy tắc DQDL, kết hợp với AWS Step Functions, Amazon EventBridge, AWS Lambda và Amazon SNS để tự động điều phối và gửi cảnh báo. Bài viết cũng phân tích cách xây dựng Quality Gate và những giới hạn của các quy tắc kiểm tra nhằm đảm bảo dữ liệu đủ tin cậy trước khi đưa vào phân tích.</p>
