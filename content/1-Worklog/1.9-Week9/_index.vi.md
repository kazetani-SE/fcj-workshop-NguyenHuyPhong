---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

<style>
table {
  width: 100%;
  table-layout: fixed;
}
th:nth-child(1), td:nth-child(1) { width: 7%; }
th:nth-child(2), td:nth-child(2) { width: 53%; }
th:nth-child(3), td:nth-child(3) { width: 12%; }
th:nth-child(4), td:nth-child(4) { width: 12%; }
th:nth-child(5), td:nth-child(5) { width: 16%; word-break: break-all; }
</style>

### Mục tiêu tuần 9:

- Tìm hiểu lý thuyết và thực hành các phương thức cân bằng tải (Load Balancing) kết hợp với Nginx để chuẩn bị nội dung cho Workshop.
- Đẩy mạnh hoàn thiện các chức năng của dự án nhóm, rà soát và vá các lỗ hổng phát sinh khi deploy.
- Hoàn thiện phần hình ảnh, sơ đồ và chỉnh sửa bản thảo cuối cùng cho bài Blog 1.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Tìm hiểu các phương thức Load Balancing:** <br>&emsp; + Nghiên cứu nguyên lý hoạt động của Load Balancer trên AWS (ALB, NLB) và các thuật toán phân tải phổ biến (Round Robin, Least Connections, IP Hash). <br>&emsp; + So sánh ưu, nhược điểm của từng phương thức khi áp dụng cho các loại ứng dụng khác nhau. | 09/11/2026 | 09/11/2026 | <https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html> |
| 3 | - **Tìm hiểu Nginx & Thực hành Lab Load Balancing:** <br>&emsp; + Tìm hiểu cách cấu hình Nginx làm Reverse Proxy và Load Balancer. <br>&emsp; + Thực hành lab triển khai thử nghiệm các phương thức cân bằng tải đã học trên môi trường máy chủ ảo. | 10/11/2026 | 10/11/2026 | <https://nginx.org/en/docs/http/load_balancing.html> |
| 4 | - **Code Project (Hoàn thiện & Vá lỗi deploy):** <br>&emsp; + Đẩy mạnh hoàn thành các tính năng còn lại của dự án nhóm. <br>&emsp; + Kiểm tra và vá các lỗ hổng cấu hình (Security Group, quyền IAM, biến môi trường) khi deploy lên AWS. | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| 5 | - **Thực hành Lab cuối & Hoàn thiện Blog 1:** <br>&emsp; + Thực hành bài lab cuối cùng về cân bằng tải để ghi nhận đầy đủ kết quả và hình ảnh minh họa. <br>&emsp; + Hoàn thiện bản thảo bài Blog 1. | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html> |
| 6 | - **Code Project (Tối ưu & Kiểm thử):** <br>&emsp; + Tiếp tục fix bug, tối ưu luồng xử lý và kiểm tra tính ổn định của dự án trên môi trường deploy. | 13/11/2026 | 13/11/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |

### Kết quả đạt được tuần 9:

- **Nắm được kỹ thuật cân bằng tải:** Hiểu rõ sự khác biệt giữa các thuật toán cân bằng tải, biết cách cấu hình Nginx làm Load Balancer.
- **Nâng cao tính an toàn và hoàn thiện dự án:** Đã phát hiện và xử lý kịp thời các lỗ hổng cấu hình khi đưa ứng dụng lên môi trường AWS thực tế, giúp hệ thống vận hành ổn định hơn.
- **Sẵn sàng nội dung Blog 1:** Bản thảo bài viết đầu tiên đã được chỉnh sửa hoàn chỉnh về cả nội dung kỹ thuật lẫn hình ảnh minh họa.