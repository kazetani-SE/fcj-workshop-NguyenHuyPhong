---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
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

### Mục tiêu tuần 6:

- Khởi tạo cấu trúc source code, thiết lập kho lưu trữ (Git) và phân chia công việc ban đầu cho dự án nhóm.
- Tìm hiểu tổng quan về các phương thức kết nối mạng và dịch vụ liên kết hệ thống trên AWS (AWS Networking & Connectivity).
- Hệ thống hóa kiến thức tổng quan về các nhóm dịch vụ lưu trữ (Storage) và cơ sở dữ liệu (Database) phổ biến trên AWS để lựa chọn giải pháp phù hợp cho dự án.
- Làm quen với hệ sinh thái dịch vụ Trí tuệ nhân tạo (AI) và Học máy (Machine Learning) của AWS ở mức độ nhập môn.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Khởi tạo dự án nhóm (Setup Project):** <br>&emsp; + Tạo repository trên GitHub, thống nhất quy tắc đặt tên nhánh (branching) và cấu trúc thư mục cho Frontend/Backend. <br>&emsp; + Thiết lập môi trường phát triển cục bộ (local environment) và phân chia các module chức năng cơ bản cho từng thành viên. | 19/10/2026 | 19/10/2026 | |
| 3 | - **Tìm hiểu về kết nối trên AWS (AWS Connectivity):** <br>&emsp; + Nghiên cứu tổng quan các phương thức kết nối giữa các VPC và mạng bên ngoài như VPC Peering, Transit Gateway và AWS PrivateLink. <br>&emsp; + So sánh ưu nhược điểm và trường hợp sử dụng của từng giải pháp kết nối để áp dụng khi mở rộng hệ thống. | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-peering.html> <br> <https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/introduction.html> |
| 4 | - **Tìm hiểu tổng quan nhóm dịch vụ Lưu trữ (AWS Storage):** <br>&emsp; + Phân biệt rõ 3 loại lưu trữ chính: Object Storage (Amazon S3), Block Storage (Amazon EBS) và File Storage (Amazon EFS). <br>&emsp; + Tìm hiểu các lớp lưu trữ (Storage Classes) của S3 để tối ưu chi phí cho dữ liệu ít truy cập. | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/storage-services.html> |
| 5 | - **Tìm hiểu tổng quan nhóm dịch vụ Cơ sở dữ liệu (AWS Database):** <br>&emsp; + So sánh sự khác biệt giữa cơ sở dữ liệu quan hệ (Amazon RDS, Amazon Aurora) và phi quan hệ NoSQL (Amazon DynamoDB). <br>&emsp; + Đánh giá và chốt lựa chọn loại database phù hợp với cấu trúc dữ liệu của dự án nhóm. | 22/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/database.html> |
| 6 | - **Tìm hiểu tổng quan về AI và Machine Learning (AI & ML):** <br>&emsp; + Khám phá bức tranh tổng thể về các dịch vụ AI/ML trên AWS theo 3 tầng: hạ tầng ML, nền tảng xây dựng mô hình (Amazon SageMaker) và các dịch vụ AI tích hợp sẵn qua API (Amazon Bedrock, Rekognition, Comprehend). <br>&emsp; + Thảo luận ý tưởng xem có thể tích hợp tính năng AI đơn giản nào vào dự án nhóm hay không. | 23/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/machine-learning.html> |

### Kết quả đạt được tuần 6:

- **Sẵn sàng nền tảng cho dự án nhóm:** Đã khởi tạo xong kho lưu trữ mã nguồn, thống nhất quy trình làm việc nhóm và chuẩn bị xong môi trường lập trình để bắt đầu giai đoạn phát triển tính năng.
- **Mở rộng góc nhìn về kiến trúc mạng AWS:** Hiểu được cách các mạng VPC giao tiếp với nhau thông qua VPC Peering hoặc Transit Gateway, thay vì chỉ gói gọn trong một VPC đơn lẻ như các tuần đầu.
- **Nắm vững bức tranh tổng quan về Storage và Database:** Phân biệt được khi nào nên dùng S3, EBS hay EFS cho bài toán lưu trữ, cũng như nắm được tiêu chí chọn lựa giữa RDS (SQL) và DynamoDB (NoSQL) cho từng loại dữ liệu cụ thể.
- **Tiếp cận khái niệm AI/ML trên đám mây:** Nắm được tên gọi và công dụng cơ bản của các dịch vụ AI phổ biến như Amazon Bedrock hay Amazon Rekognition, mở ra hướng tiếp cận mới để nâng cấp tính năng cho ứng dụng sau này.