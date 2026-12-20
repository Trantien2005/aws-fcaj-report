---
title: "5.5.3. Truy vấn dữ liệu Spotify"
weight: 3
translationKey: "spotify-5-5-3"
---

{{< workshopstyle >}}

**Truy vấn để tạo dashboard**

**Tính tổng nghệ sĩ, bài hát và album** 

![](/aws-fcaj-report/images/workshop/image48.png)

T**op 10 nghệ sĩ theo followers** .

![](/aws-fcaj-report/images/workshop/image49.png)

**Số lượng bài hát phát hành theo năm** 

![](/aws-fcaj-report/images/workshop/image50.png)

**Top 10 Tracks** .

![](/aws-fcaj-report/images/workshop/image51.png)

**Track Popularity Distribution** 

![](/aws-fcaj-report/images/workshop/image52.png)

**Phân tích Top 10 Genres** 

![](/aws-fcaj-report/images/workshop/image53.png)

**Average Artist Popularity by Genre** 

![](/aws-fcaj-report/images/workshop/image54.png)

**Albums Released by Year** 

![](/aws-fcaj-report/images/workshop/image55.png)

**Track Duration Distribution** 

![](/aws-fcaj-report/images/workshop/image56.png)

**Kết quả**

Amazon Athena đã được cấu hình với AWS Glue Data Catalog và vị trí lưu kết quả truy vấn trên Amazon S3 Reports. Hệ thống hỗ trợ truy vấn dữ liệu Spotify theo từng batch, tạo nền tảng để tổng hợp các chỉ số KPI và xây dựng báo cáo phân tích trong các bước tiếp theo.

**Bước tiếp theo**

Tiếp tục thực hiện **[5.5.4. Tạo báo cáo với Lambda]({{< relref "/5-Workshop/5.5-build-the-analytics-system/5.5.4-deploy-lambda-analytics-worker" >}})**.
