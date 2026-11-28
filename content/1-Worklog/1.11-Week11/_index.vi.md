---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

- Tìm hiểu các dịch vụ mở rộng về API, điều phối quy trình Serverless và theo dõi phân tán (**Amazon API Gateway**, **AWS Step Functions**, **AWS X-Ray**).
- Làm quen với hệ sinh thái Container trên AWS (**Amazon ECR**, **Amazon ECS**, **AWS Fargate**, tổng quan **Amazon EKS**).
- Tham gia sự kiện chia sẻ chuyên đề của cộng đồng AWS và bắt đầu chuẩn bị tài liệu kỹ thuật nghiệm thu dự án nhóm.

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
| 2 | - **Tìm hiểu Amazon API Gateway:** <br>&emsp; + Phân biệt REST API và HTTP API, cách cấu hình Stage, Throttling, CORS và tích hợp xác thực (IAM, Lambda Authorizer, Cognito) <br>&emsp; + **Thực hành:** Tạo thử HTTP API kết nối với AWS Lambda | 23/11/2026 | 23/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html |
| 3 | - **Tìm hiểu AWS Step Functions & AWS X-Ray:** <br>&emsp; + Nắm khái niệm State Machine, phân biệt Standard và Express Workflows để điều phối nhiều bước xử lý Serverless <br>&emsp; + Tìm hiểu cơ chế distributed tracing của AWS X-Ray để theo dõi độ trễ qua từng service | 24/11/2026 | 24/11/2026 | https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html <br> https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html |
| 4 | - **Tham gia sự kiện chuyên đề AWS:** <br>&emsp; + Tham dự buổi tech talk / community meetup chia sẻ về kiến trúc Cloud hiện đại và kinh nghiệm triển khai thực tế trên AWS <br>&emsp; + Ghi chú các kinh nghiệm thực tế và giao lưu cùng các thành viên trong cộng đồng | 25/11/2026 | 25/11/2026 | https://aws.amazon.com/events/ |
| 5 | - **Tìm hiểu nhóm dịch vụ Container (ECR, ECS, Fargate, EKS):** <br>&emsp; + Tìm hiểu cách lưu trữ Docker image trên Amazon ECR, cơ chế chạy container không cần quản lý server với ECS Fargate và tổng quan về Kubernetes trên Amazon EKS | 26/11/2026 | 26/11/2026 | https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html <br> https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html |
| 6 | - **Rà soát & viết tài liệu dự án nhóm:** <br>&emsp; + Tổng hợp sơ đồ kiến trúc, danh sách dịch vụ sử dụng và hướng dẫn cài đặt, vận hành cho dự án nhóm <br>&emsp; + Dọn dẹp các tài nguyên thử nghiệm không còn sử dụng để kiểm soát chi phí | 27/11/2026 | 27/11/2026 | https://docs.aws.amazon.com/ |

### Kết quả đạt được tuần 11:

- Hiểu rõ cách mở rộng kiến trúc Serverless thông qua việc kết hợp **API Gateway**, **Step Functions** và **AWS X-Ray** để quản lý luồng API và truy vết lỗi tập trung.
- Nắm được bức tranh tổng quan về các dịch vụ chạy Container trên AWS (**ECR**, **ECS Fargate**, **EKS**) và tiêu chí lựa chọn giữa chạy trên EC2, ECS Fargate hay EKS.
- Tích lũy thêm góc nhìn thực tế qua sự kiện chuyên đề và hoàn thiện bộ tài liệu mô tả kiến trúc cho dự án nhóm.