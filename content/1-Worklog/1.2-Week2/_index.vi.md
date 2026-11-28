---
title: "Worklog Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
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

### Mục tiêu tuần 2:

- Hiểu kiến trúc mạng cơ bản trên AWS thông qua dịch vụ Amazon VPC (Subnet, Internet Gateway, Route Table).
- Nắm được cách khởi tạo máy chủ ảo EC2 trong môi trường mạng Public và Private, cùng các lớp tường lửa bảo vệ như Security Group và Network ACL.
- Tìm hiểu cách truy cập an toàn vào máy chủ EC2 nằm trong mạng nội bộ (Private Subnet) thông qua AWS Systems Manager (SSM) và VPC Endpoint mà không cần mở cổng SSH công khai hay đi qua Bastion Host.
- Làm quen với mô hình kết nối mạng hybrid cơ bản thông qua Site-to-Site VPN.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Khởi tạo hệ thống mạng cơ bản (Amazon VPC):** <br>&emsp; + Tìm hiểu khái niệm VPC, dải địa chỉ IP (CIDR) và cách chia mạng con. <br>&emsp; + Tạo 1 VPC mới gồm 2 Public Subnet và 2 Private Subnet nằm ở các Availability Zone khác nhau. <br>&emsp; + Khởi tạo Internet Gateway (IGW) và cấu hình Route Table để định tuyến lưu lượng ra Internet cho Public Subnet. | 21/09/2026 | 21/09/2026 | 1. <https://000003.awsstudygroup.com/1-introduce/> <br> 2. <https://www.youtube.com/watch?si=KN6VExYjvDvSNst9&v=fVhBPuI54o8&feature=youtu.be> |
| 3 | - **Khởi tạo máy chủ EC2 và cấu hình bảo mật mạng:** <br>&emsp; + Tạo 2 máy chủ ảo EC2: 1 instance đặt trong Public Subnet và 1 instance đặt trong Private Subnet. <br>&emsp; + Tìm hiểu sự khác nhau giữa Security Group (Stateful) và Network ACL (Stateless). <br>&emsp; + Tạo và gán Security Group cùng NACL phù hợp cho từng EC2 và Subnet tương ứng. | 22/09/2026 | 22/09/2026 | 1. <https://000003.awsstudygroup.com/1-introduce/> <br> 2. <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-tutorials-intro.html> <br> 3. <https://www.youtube.com/watch?si=KN6VExYjvDvSNst9&v=fVhBPuI54o8&feature=youtu.be> |
| 4 | - **Cấu hình IAM Role cho AWS Systems Manager (SSM):** <br>&emsp; + Tìm hiểu cách quản lý và truy cập vào EC2 mà không cần dùng SSH Key hay mở port 22. <br>&emsp; + Tạo IAM Role với quyền `AmazonSSMManagedInstanceCore` và gắn vào cả 2 máy chủ EC2 vừa tạo để cho phép SSM kết nối. | 23/09/2026 | 24/09/2026 | 1. <https://000003.awsstudygroup.com/1-introduce/> <br> 2. <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-tutorials-intro.html> <br> 3. <https://www.youtube.com/watch?si=KN6VExYjvDvSNst9&v=fVhBPuI54o8&feature=youtu.be> |
| 5 | - **Triển khai VPC Endpoint kết nối EC2 Private:** <br>&emsp; + Tìm hiểu cơ chế hoạt động của Interface VPC Endpoint (AWS PrivateLink). <br>&emsp; + Tạo các VPC Endpoint cần thiết cho SSM (`ssm`, `ssmmessages`, `ec2messages`) trong VPC. <br>&emsp; + Thực hành kết nối trực tiếp vào EC2 Private qua Session Manager mà không cần đi trung gian qua EC2 Public hay dùng NAT Gateway. | 25/09/2026 | 28/09/2026 | 1. <https://000003.awsstudygroup.com/1-introduce/> <br> 2. <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-tutorials-intro.html> |
| 6 | - **Tìm hiểu và cấu hình kết nối Site-to-Site VPN:** <br>&emsp; + Tìm hiểu tổng quan về kiến trúc kết nối mạng giữa hạ tầng tại chỗ (On-premises) và AWS VPC thông qua Site-to-Site VPN. <br>&emsp; + Thực hành cấu hình các thành phần cơ bản như Customer Gateway, Virtual Private Gateway và thiết lập đường hầm VPN kết nối. | 25/09/2026 | 25/09/2026 | 1. <https://000003.awsstudygroup.com/1-introduce/> |

### Kết quả đạt được tuần 2:

- **Hiểu và tự tay dựng được hạ tầng mạng VPC cơ bản:** Nắm vững cách phân chia Public Subnet và Private Subnet, hiểu được đường đi của gói tin thông qua Internet Gateway và Route Table.
- **Triển khai và bảo vệ máy chủ EC2 ở nhiều lớp:** Biết cách khởi tạo EC2 trong các vùng mạng khác nhau và phân biệt rõ cơ chế hoạt động giữa Security Group (lọc ở mức instance) với Network ACL (lọc ở mức subnet) để kiểm soát luồng truy cập vào/ra.
- **Làm chủ phương pháp truy cập EC2 Private an toàn:** Thay vì phải dựng Bastion Host trên Public Subnet hay mở cổng SSH tiềm ẩn rủi ro bảo mật, đã biết cách kết hợp IAM Role, AWS Systems Manager (Session Manager) và VPC Endpoint để truy cập trực tiếp vào máy chủ nội bộ qua mạng riêng của AWS.
- **Có cái nhìn tổng quan về kết nối mạng Hybrid:** Hiểu được cách thức thiết lập đường truyền mã hóa Site-to-Site VPN để nối mạng nội bộ bên ngoài với môi trường đám mây AWS.