---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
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

### Mục tiêu tuần 3:

- Hoàn thiện việc tìm hiểu và thực hành kết nối mạng riêng ảo Site-to-Site VPN trên AWS.
- Tham gia sự kiện công nghệ về trí tuệ nhân tạo (AWS AI Event) để mở rộng góc nhìn thực tế về ứng dụng AI trên nền tảng đám mây.
- Làm quen với dịch vụ lưu trữ đối tượng Amazon S3 và dịch vụ phân phối nội dung toàn cầu Amazon CloudFront.
- Nắm bắt các khái niệm tổng quan về quy trình DevOps và hệ sinh thái công cụ hỗ trợ trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Hoàn thiện thực hành Site-to-Site VPN:** <br>&emsp; + Tìm hiểu mô hình kết nối mạng từ môi trường giả lập On-premises lên AWS VPC thông qua Customer Gateway và Virtual Private Gateway. <br>&emsp; + Cấu hình định tuyến (Route Propagation) và kiểm tra khả năng giao tiếp giữa hai môi trường mạng. | 25/09/2026 | 28/09/2026 | <https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html> |
| 3 | - **Tham gia sự kiện AWS AI Event:** <br>&emsp; + Lắng nghe các chia sẻ về xu hướng ứng dụng AI/Generative AI trên nền tảng AWS. <br>&emsp; + Tìm hiểu tổng quan các dịch vụ AI tiêu biểu của AWS và ghi chú các kiến thức thực tiễn phục vụ định hướng học tập. | 29/09/2026 | 29/09/2026 |
| 4 | - **Tìm hiểu và thực hành cơ bản với Amazon S3:** <br>&emsp; + Tìm hiểu các khái niệm cốt lõi của S3 như Bucket, Object, Storage Classes và cơ chế phân quyền truy cập (Bucket Policy, Block Public Access). <br>&emsp; + **Thực hành:** Tạo S3 Bucket, tải tệp tin lên hệ thống và thử nghiệm cấu hình lưu trữ trang web tĩnh (Static Website Hosting) cơ bản. | 30/09/2026 | 30/09/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> |
| 5 | - **Tìm hiểu và cấu hình Amazon CloudFront:** <br>&emsp; + Tìm hiểu khái niệm CDN (Content Delivery Network), cơ chế lưu đệm (Caching) tại các Edge Location để giảm độ trễ tải trang. <br>&emsp; + **Thực hành:** Tạo CloudFront Distribution kết nối với S3 Bucket vừa tạo và kiểm tra khả năng truy xuất dữ liệu qua tên miền của CloudFront. | 01/10/2026 | 01/10/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html> |
| 6 | - **Tìm hiểu tổng quan quy trình DevOps:** <br>&emsp; + Nghiên cứu các khái niệm cơ bản về văn hóa DevOps, quy trình CI/CD (Tích hợp liên tục và Triển khai liên tục) và Infrastructure as Code (IaC). <br>&emsp; + Tìm hiểu tổng quan bộ dịch vụ hỗ trợ DevOps trên AWS (như CodeCommit, CodeBuild, CodeDeploy, CodePipeline). | 02/10/2026 | 02/10/2026 | <https://www.geeksforgeeks.org/devops/introduction-to-devops/> <br> <https://aws.amazon.com/vi/devops/> |

### Kết quả đạt được tuần 3:

- **Hoàn tất kết nối mạng hybrid cơ bản:** Hiểu được cách thức hoạt động của kết nối Site-to-Site VPN, cách thiết lập các thành phần gateway và bảng định tuyến để kết nối an toàn giữa hạ tầng bên ngoài với VPC trên AWS.
- **Mở rộng góc nhìn về AI trên Cloud:** Thông qua sự kiện AWS AI Event, nắm được bức tranh tổng thể về cách các doanh nghiệp đang ứng dụng trí tuệ nhân tạo trên nền tảng đám mây, từ đó định hình rõ hơn các dịch vụ có thể tìm hiểu thêm trong giai đoạn tiếp theo.
- **Nắm vững thao tác lưu trữ và phân phối nội dung tĩnh:** Biết cách tạo, quản lý dữ liệu trên Amazon S3 và kết hợp với Amazon CloudFront để tăng tốc độ truy cập nội dung tĩnh một cách an toàn thay vì mở công khai trực tiếp S3 Bucket.
- **Hiểu nền tảng quy trình DevOps:** Nắm được mục tiêu cốt lõi của DevOps trong việc tự động hóa quy trình phát triển và vận hành phần mềm, làm tiền đề để tiếp cận các công cụ CI/CD trong những tuần sau.