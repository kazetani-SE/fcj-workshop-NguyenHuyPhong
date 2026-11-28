---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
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

### Mục tiêu tuần 7:

- Tìm hiểu tổng quan các nhóm dịch vụ quản trị cốt lõi trên AWS: Phân tích dữ liệu (Data Analytics), Bảo mật (Security), Giám sát (Monitoring), Quản trị & Tuân thủ (Governance & Compliance) và hệ sinh thái hỗ trợ.
- Bắt đầu khởi tạo hạ tầng thực tế trên AWS và phát triển các chức năng đầu tiên cho dự án nhóm.
- Chọn chủ đề chuyên sâu và bắt đầu nghiên cứu tài liệu kỹ thuật để chuẩn bị viết bài Blog đầu tiên.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Tìm hiểu Data Analytics & AWS Security:** <br>&emsp; + Nắm tổng quan luồng xử lý và phân tích dữ liệu cơ bản trên AWS (Amazon Athena, AWS Glue, Amazon QuickSight). <br>&emsp; + Tìm hiểu các lớp bảo mật cốt lõi bảo vệ ứng dụng và dữ liệu (AWS WAF, AWS Shield, AWS KMS, Amazon GuardDuty). | 26/10/2026 | 26/10/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/analytics.html> <br> <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/security-services.html> |
| 3 | - **Tìm hiểu Monitoring, Governance & Support:** <br>&emsp; + Nắm cách theo dõi log, hiệu năng và lịch sử thao tác qua CloudWatch và CloudTrail. <br>&emsp; + Tìm hiểu tổng quan về quản trị tài khoản tập trung (AWS Organizations, AWS Config) và hệ sinh thái AWS Marketplace / Partner Network. | 27/10/2026 | 27/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> <br> <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html> |
| 4 | - **Code Project (Dựng hạ tầng AWS):** <br>&emsp; + Khởi tạo hạ tầng mạng (VPC, Public/Private Subnet, Security Group) cho dự án nhóm. <br>&emsp; + Tạo cơ sở dữ liệu RDS, bucket S3 và cấu hình kết nối môi trường phát triển. | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html> |
| 5 | - **Nghiên cứu chuyên đề cho Blog 1:** <br>&emsp; + Lựa chọn chủ đề kỹ thuật chuyên sâu cho bài Blog đầu tiên. <br>&emsp; + Đọc tài liệu chuyên sâu, phân tích cơ chế hoạt động và các trường hợp ứng dụng thực tế để lên dàn ý chi tiết. | 29/10/2026 | 29/10/2026 | <https://docs.aws.amazon.com/> |
| 6 | - **Code Project (Phát triển tính năng):** <br>&emsp; + Tiếp tục lập trình các API và module nghiệp vụ chính của dự án nhóm. <br>&emsp; + Kiểm thử kết nối giữa source code Backend và hạ tầng AWS vừa thiết lập. | 30/10/2026 | 30/10/2026 | <https://docs.aws.amazon.com/sdk-for-java/> |

### Kết quả đạt được tuần 7:

- **Hoàn thiện bức tranh tổng quan về quản trị trên AWS:** Nắm được vai trò của từng nhóm dịch vụ từ phân tích dữ liệu, bảo mật đa lớp đến giám sát và quản trị tài khoản, giúp hiểu rõ cách một hệ thống trên cloud được vận hành an toàn.
- **Đưa hạ tầng dự án nhóm vào hoạt động:** Thiết lập xong môi trường mạng, cơ sở dữ liệu và lưu trữ trên AWS, tạo nền tảng để cả nhóm bắt đầu code và tích hợp dịch vụ thực tế.
- **Định hình nội dung cho Blog 1:** Xác định được chủ đề kỹ thuật rõ ràng, thu thập đủ tài liệu gốc từ AWS Docs và xây dựng được khung sườn chi tiết cho bài viết.