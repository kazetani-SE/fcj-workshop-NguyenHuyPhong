---
title: "Worklog Tuần 12"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

- Tìm hiểu tổng quan về **Infrastructure as Code (IaC)** và bộ công cụ **CI/CD** trên AWS (**AWS CloudFormation**, **AWS CDK**, **CodePipeline**, **CodeBuild**).
- Khám phá dịch vụ Generative AI được quản lý của AWS (**Amazon Bedrock**) và các khái niệm cơ bản về Foundation Models, Knowledge Bases.
- Tham gia buổi tổng kết chương trình, nghiệm thu dự án nhóm và hoàn thiện toàn bộ báo cáo thực tập.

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
| 2 | - **Tìm hiểu Infrastructure as Code (CloudFormation & AWS CDK):** <br>&emsp; + Nắm khái niệm Stack, Template (YAML/JSON) và cơ chế Drift Detection của AWS CloudFormation <br>&emsp; + Tìm hiểu cách dùng AWS CDK để định nghĩa hạ tầng bằng ngôn ngữ lập trình quen thuộc | 30/11/2026 | 30/11/2026 | https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html <br> https://docs.aws.amazon.com/cdk/v2/guide/home.html |
| 3 | - **Tìm hiểu bộ công cụ CI/CD trên AWS (CodeCommit, CodeBuild, CodeDeploy, CodePipeline):** <br>&emsp; + Nắm luồng tự động hóa build, test và deploy ứng dụng lên EC2/ECS thông qua file cấu hình `buildspec.yml` và `appspec.yml` | 01/12/2026 | 01/12/2026 | https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html <br> https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html |
| 4 | - **Tìm hiểu Amazon Bedrock (Generative AI):** <br>&emsp; + Tìm hiểu cách truy cập các Foundation Models qua API, khái niệm Guardrails kiểm soát nội dung và cách tích hợp Knowledge Bases (RAG) | 02/12/2026 | 02/12/2026 | https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html |
| 5 | - **Tham gia sự kiện Demo Day / Tổng kết khóa thực tập:** <br>&emsp; + Tham dự phiên trình bày, demo sản phẩm dự án của các nhóm trong chương trình First Cloud AI Journey <br>&emsp; + Lắng nghe nhận xét, góp ý từ mentor và các anh chị Solutions Architect | 03/12/2026 | 03/12/2026 | https://aws.amazon.com/events/ |
| 6 | - **Hoàn thiện báo cáo & Tổng kết kỳ thực tập:** <br>&emsp; + Rà soát lại toàn bộ nội dung Worklog, Proposal, Blogs, Events và trang Tự đánh giá trên hệ thống báo cáo Hugo <br>&emsp; + Kiểm tra lần cuối tài khoản AWS, đảm bảo toàn bộ tài nguyên phát sinh chi phí đã được dọn dẹp sạch sẽ | 04/12/2026 | 04/12/2026 | https://docs.aws.amazon.com/ |

### Kết quả đạt được tuần 12:

- Nắm được tư duy quản lý hạ tầng bằng mã nguồn (**CloudFormation**, **AWS CDK**) và cách xây dựng đường ống triển khai tự động (**CodePipeline**, **CodeBuild**) thay cho thao tác thủ công trên Console.
- Hiểu cách thức hoạt động và các tính năng cốt lõi của **Amazon Bedrock** khi tích hợp Generative AI vào ứng dụng thực tế.
- Hoàn thành buổi demo tổng kết dự án nhóm, tiếp thu nhiều kinh nghiệm thực tế từ mentor và hoàn tất toàn bộ hồ sơ báo cáo thực tập.