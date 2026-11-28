---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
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

### Mục tiêu tuần 4:

- Nắm được quy trình triển khai (deploy) một ứng dụng Backend (file `.jar`) cơ bản lên máy chủ ảo Amazon EC2.
- Biết cách khởi tạo cơ sở dữ liệu quan hệ trên dịch vụ Amazon RDS và kết nối an toàn với Backend trên EC2.
- Thực hành triển khai giao diện Frontend dưới dạng Static Website lên Amazon S3 và kết nối gọi API tới Backend.
- Làm quen với dịch vụ giám sát hệ thống Amazon CloudWatch và hiểu cách sử dụng địa chỉ IP tĩnh (Elastic IP) khi vận hành ứng dụng.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Triển khai ứng dụng Backend (.jar) lên EC2:** <br>&emsp; + Cài đặt môi trường Java (JDK) phù hợp trên máy chủ EC2. <br>&emsp; + Tải file đóng gói `.jar` lên server, mở cổng (Port) tương ứng trên Security Group và chạy thử nghiệm ứng dụng. | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html> |
| 3 | - **Khởi tạo và kết nối Amazon RDS:** <br>&emsp; + Tìm hiểu tổng quan về dịch vụ cơ sở dữ liệu quản lý Amazon RDS. <br>&emsp; + Tạo một DB Instance cơ bản (MySQL/PostgreSQL) trong Private Subnet, cấu hình Security Group cho phép EC2 truy cập và kết nối thành công với ứng dụng Backend. | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.html> |
| 4 | - **Triển khai Frontend lên S3 và kết nối Backend:** <br>&emsp; + Build source code Frontend thành các file tĩnh và upload lên Amazon S3 Bucket đã bật tính năng Static Website Hosting. <br>&emsp; + Cấu hình địa chỉ API (endpoint) và xử lý CORS cơ bản để Frontend trên S3 giao tiếp được với Backend đang chạy trên EC2. | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html> |
| 5 | - **Làm quen và giám sát với Amazon CloudWatch:** <br>&emsp; + Tìm hiểu cách CloudWatch thu thập các chỉ số (Metrics) như CPU, Network của EC2 và RDS. <br>&emsp; + Thử tạo một cảnh báo cơ bản (CloudWatch Alarm) gửi thông báo qua email khi mức sử dụng CPU vượt ngưỡng cho phép. | 08/10/2026 | 08/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |
| 6 | - **Sử dụng Elastic IP để cố định địa chỉ triển khai:** <br>&emsp; + Tìm hiểu vấn đề thay đổi Public IP mỗi khi khởi động lại (Stop/Start) EC2. <br>&emsp; + Cấp phát một địa chỉ Elastic IP, gắn (Associate) vào EC2 đang chạy Backend và cập nhật lại cấu hình kết nối cho ổn định. | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html> |

### Kết quả đạt được tuần 4:

- **Hoàn thiện luồng triển khai ứng dụng Full-stack cơ bản trên AWS:** Đã biết cách kết hợp nhiều dịch vụ nền tảng đã học ở các tuần trước (S3, EC2, RDS, VPC) để đưa một ứng dụng hoàn chỉnh gồm Frontend, Backend và Database lên môi trường cloud.
- **Hiểu rõ cách kết nối giữa các tầng dịch vụ:** Nắm được cách cấu hình Security Group theo đúng nguyên tắc bảo mật (chỉ mở cổng cần thiết cho phép EC2 kết nối tới RDS) cũng như cách xử lý cấu hình để giao diện tĩnh trên S3 gọi được API từ máy chủ EC2.
- **Chủ động hơn trong việc giám sát và vận hành:** Làm quen được với giao diện theo dõi hiệu năng trên Amazon CloudWatch để quan sát tình trạng hoạt động của tài nguyên, đồng thời biết cách dùng Elastic IP để giữ cố định địa chỉ truy cập cho máy chủ Backend.