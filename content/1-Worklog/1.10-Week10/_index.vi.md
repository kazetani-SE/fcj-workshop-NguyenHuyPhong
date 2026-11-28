---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

- Hoàn thiện bài **Blog về Load Balancing & Nginx** từ kết quả thực hành tuần trước.
- Nghiên cứu chuyên sâu về tối ưu chi phí hạ tầng AWS (**FinOps**) và hoàn thành bài **Blog thứ hai** theo chủ đề này.
- Hoàn tất phát triển, vá lỗi và kiểm thử toàn diện cho dự án nhóm.

### Các công việc cần triển khai trong tuần này:

<style>
table { width: 100%; table-layout: fixed; border-collapse: collapse; }
th:nth-child(1), td:nth-child(1) { width: 7%; }
th:nth-child(2), td:nth-child(2) { width: 53%; }
th:nth-child(3), td:nth-child(3) { width: 12%; }
th:nth-child(4), td:nth-child(4) { width: 12%; }
th:nth-child(5), td:nth-child(5) { width: 16%; word-break: break-all; }
</style>

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Viết bài Blog (Load Balancing & Nginx):** <br>&emsp; + Tổng hợp lý thuyết, sơ đồ luồng và ảnh chụp kết quả lab từ tuần 9 <br>&emsp; + Hoàn thiện nội dung chi tiết cho bài Blog về các phương thức cân bằng tải và cấu hình Nginx | 16/11/2026 | 16/11/2026 | https://nginx.org/en/docs/http/load_balancing.html |
| 3 | - **Phát triển dự án nhóm:** <br>&emsp; + Rà soát lần cuối và vá các lỗ hổng bảo mật, cấu hình mạng khi deploy ứng dụng lên AWS <br>&emsp; + Tiếp tục hoàn thiện các phần giao diện và API còn lại | 17/11/2026 | 17/11/2026 | https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html |
| 4 | - **Nghiên cứu nội dung Blog (FinOps trên AWS):** <br>&emsp; + Phân tích các bẫy chi phí thường gặp (duy trì 2 NAT Gateway, chạy thừa ECS Fargate & RDS Multi-AZ, Public IPv4 mồ côi) <br>&emsp; + Nghiên cứu giải pháp thay thế NAT Gateway bằng Security Group 3 lớp + S3 Gateway VPC Endpoint, tối ưu ECS Auto Scaling và RDS Single-AZ | 18/11/2026 | 18/11/2026 | https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html <br> https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html |
| 5 | - **Viết bài Blog (FinOps trên AWS):** <br>&emsp; + Nghiên cứu cách kiểm toán Public IPv4 bằng VPC IPAM và tận dụng hạn mức miễn phí (SSM Parameter Store, CloudWatch Retention, ECR Lifecycle Policy) <br>&emsp; + Tổng hợp số liệu so sánh chi phí trước/sau và viết hoàn chỉnh bài Blog về FinOps trên AWS | 19/11/2026 | 19/11/2026 | https://docs.aws.amazon.com/vpc/latest/ipam/public-ip-insights.html <br> https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html |
| 6 | - **Hoàn thiện dự án nhóm:** <br>&emsp; + Hoàn tất toàn bộ tính năng, chạy kiểm thử End-to-End và đóng gói tài liệu kỹ thuật cho dự án nhóm | 20/11/2026 | 20/11/2026 | https://docs.aws.amazon.com/ |

### Kết quả đạt được tuần 10:

- **Hoàn thiện bài Blog về Load Balancing & Nginx:** Hệ thống hóa đầy đủ kiến thức lý thuyết và kết quả thực hành cân bằng tải thành bài viết hoàn chỉnh.
- **Hoàn thiện bài Blog về FinOps trên AWS:** Hoàn tất bản thảo bài viết chia sẻ các cách tối ưu chi phí vận hành hạ tầng (thay NAT Gateway bằng Security Group 3 lớp + S3 Gateway Endpoint, tối ưu ECS Auto Scaling, RDS Single-AZ, dọn Public IPv4 thừa và tận dụng gói miễn phí).
- **Hoàn thiện dự án nhóm:** Xử lý các vấn đề bảo mật khi deploy, hoàn thành kiểm thử toàn bộ luồng nghiệp vụ và sẵn sàng cho giai đoạn báo cáo.