---
title: "Các bài blog"
date: 2026-12-22
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

## [Blog 1 - AWS Storage Blog | Lưu mọi thứ trên Amazon S3 có thực sự rẻ?]({{< relref "/3-blogsposted/3.1-blog1" >}})

Bài viết tìm hiểu cách quản lý chi phí lưu trữ Amazon S3 khi dữ liệu ngày càng tăng. Nội dung so sánh các Storage Class, trình bày cách dùng Lifecycle Rules để chuyển lớp hoặc xóa dữ liệu, đồng thời giải thích vì sao cần cân nhắc phí truy xuất, thời gian khôi phục và tần suất truy cập thay vì chỉ nhìn vào giá lưu trữ trên mỗi GB.

<div style="text-align: center; margin: 24px 0;">
  <img
    src="/aws-fcaj-report/images/3-Blogs/blog2-aws-study-group.png"
    alt="Bài viết AWS Storage Blog được đăng trên cộng đồng AWS Study Group"
    style="width: 70%; max-width: 100%; height: auto; display: block; margin: 0 auto;"
    loading="lazy"
  >
  <p><em>Hình 3.1. Bài viết AWS Storage Blog được chia sẻ trên cộng đồng AWS Study Group.</em></p>
</div>

<p>
  <strong>Liên kết bài viết:</strong>
  <a href="https://www.facebook.com/groups/awsstudygroupfcj/permalink/2368193963945562/?rdid=kQZm0cJYh2rNRpFW#" target="_blank" rel="noopener noreferrer">
    Xem bài viết AWS Storage Blog trên AWS Study Group
  </a>
</p>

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
  Nội dung tập trung so sánh <strong>Full Processing</strong>
  và <strong>Incremental Processing</strong>, tìm hiểu cách AWS Glue
  quản lý Job Bookmarks, kết hợp các phương pháp xử lý dữ liệu
  có tần suất cập nhật khác nhau, đồng thời phân tích những giới hạn
  liên quan đến dữ liệu trùng lặp, tính nhất quán và khả năng
  xử lý lại dữ liệu lịch sử.
</p>

<p>
  Qua bài viết, mình hiểu rõ hơn rằng Job Bookmarks hỗ trợ
  theo dõi tiến độ xử lý dữ liệu nhưng không tự động đảm bảo
  Exactly-once Processing. Vì vậy, Data Engineer cần kết hợp
  thêm các cơ chế như Deduplication, MERGE INTO và Apache Iceberg
  để kiểm soát dữ liệu đầu ra.
</p>

<div style="text-align: center; margin: 24px 0;">
  <img
    src="/aws-fcaj-report/images/3-Blogs/blog1-aws-study-group.png"
    alt="Bài viết AWS Glue Job Bookmarks được đăng trên cộng đồng AWS Study Group"
    style="width: 70%; max-width: 100%; height: auto; display: block; margin: 0 auto;"
    loading="lazy"
  >
  <p><em>Hình 3.2. Bài viết AWS Glue Job Bookmarks được chia sẻ trên cộng đồng AWS Study Group.</em></p>
</div>

<p>
  <strong>Liên kết bài viết:</strong>
  <a href="https://web.facebook.com/groups/awsstudygroupfcj/permalink/2371162653648693/?rdid=c0VWZr9fvxUgPJxe#" target="_blank" rel="noopener noreferrer">
    Xem bài viết AWS Glue Job Bookmarks trên AWS Study Group
  </a>
</p>

## [Blog 3 - AWS Glue Data Quality | Dữ liệu đã lên S3, nhưng liệu có đủ sạch để dùng?]({{< relref "/3-blogsposted/3.3-blog3" >}})

Bài viết tìm hiểu cách AWS Glue Data Quality sử dụng quy tắc DQDL để phát hiện dữ liệu thiếu, sai định dạng hoặc trùng lặp. Nội dung cũng trình bày cách điều phối việc kiểm tra chất lượng và gửi cảnh báo bằng AWS Step Functions, Amazon EventBridge, AWS Lambda và Amazon SNS, đồng thời phân tích vì sao chỉ dùng quy tắc kiểm tra chưa đủ để bảo đảm dữ liệu sẵn sàng cho phân tích.

<div style="text-align: center; margin: 24px 0;">
  <img
    src="/aws-fcaj-report/images/3-Blogs/blog3-aws-study-group.png"
    alt="Bài viết AWS Glue Data Quality được đăng trên cộng đồng AWS Study Group"
    style="width: 70%; max-width: 100%; height: auto; display: block; margin: 0 auto;"
    loading="lazy"
  >
  <p><em>Hình 3.3. Bài viết AWS Glue Data Quality được chia sẻ trên cộng đồng AWS Study Group.</em></p>
</div>

<p>
  <strong>Liên kết bài viết:</strong>
  <a href="https://www.facebook.com/groups/awsstudygroupFCAJ/posts/2365986600832965?notif_id=1796882908691286&amp;notif_t=group_post_approved&amp;ref=notif" target="_blank" rel="noopener noreferrer">
    Xem bài viết AWS Glue Data Quality trên AWS Study Group
  </a>
</p>
