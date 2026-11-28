---
title: "Các bài blogs đã đăng"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Phần này tổng hợp các bài blog kỹ thuật đã đăng trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) trong quá trình thực tập First Cloud AI Journey (FCAJ), chia sẻ kinh nghiệm thực tế khi triển khai, bảo mật và tối ưu chi phí hệ thống trên AWS.

### [Blog 1 - Hành trình đưa hệ thống lên AWS: Từ HTTP, HTTPS không cần domain đến 3 cách làm Load Balancer](3.1-Blog1/)
Chia sẻ quá trình từng bước đưa hệ thống gồm Frontend và Backend lên AWS: từ bản chạy HTTP thuần với Amazon S3 và EC2, bật HTTPS không cần mua tên miền riêng bằng Amazon CloudFront (kết hợp Origin Access Control cho S3 và định tuyến `/api/*`), cho đến thử nghiệm 3 cách làm Load Balancer cho Backend (chia tải ở Frontend, tự dựng Nginx Reverse Proxy trên EC2 và giải pháp managed của AWS).

### [Blog 2 - Thực chiến FinOps trên AWS: Cắt giảm >60% chi phí hạ tầng ECS Fargate & RDS mà không đánh đổi bảo mật](3.2-Blog2/)
Phân tích các bẫy chi phí phổ biến trong kiến trúc 3 tầng đa AZ trên AWS (NAT Gateway, chạy dư thừa Compute/RDS 24/7, Public IPv4 thừa và các dịch vụ tính phí cố định) và trình bày 5 chiến lược tối ưu FinOps: thay NAT Gateway bằng Security Groups 3 lớp + S3 Gateway Endpoint, co giãn ECS theo tải (`Min=1`, `Max=2`), tối ưu RDS Single-AZ với Storage Autoscaling, kiểm toán Public IPv4 và tận dụng hạn mức miễn phí của AWS.

### [Blog 3 - Session Policies trong Amazon EKS Pod Identity](3.3-Blog3/)
Giới thiệu tính năng session policies trong Amazon EKS Pod Identity, cho phép thu hẹp quyền IAM linh hoạt cho từng pod thông qua inline session policy (quyền hiệu quả = giao giữa IAM role và session policy). Giải pháp này giúp áp dụng nguyên tắc least privilege, tránh cấp dư quyền khi dùng chung IAM role, hỗ trợ cả same-account lẫn cross-account và giảm số lượng IAM role cần quản lý trong cluster lớn.
