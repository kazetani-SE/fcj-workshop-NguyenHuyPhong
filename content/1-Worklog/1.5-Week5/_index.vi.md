---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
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

### Mục tiêu tuần 5:

- Nắm vững kiến thức nền tảng về giao thức HTTP/HTTPS và cách hoạt động của bộ cân bằng tải Application Load Balancer (ALB).
- Làm quen với mô hình điện toán phi máy chủ (Serverless) thông qua dịch vụ AWS Lambda.
- Tìm hiểu tổng quan các dịch vụ truyền nhận thông điệp và điều phối sự kiện gồm Amazon SNS, Amazon SQS và Amazon EventBridge.
- Tham gia hoạt động hỗ trợ tại văn phòng và hoàn tất việc lên ý tưởng (brainstorm) cho dự án nhóm cuối kỳ.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Tìm hiểu HTTP/HTTPS và Application Load Balancer (ALB):** <br>&emsp; + Ôn tập sự khác biệt giữa giao thức HTTP và HTTPS, cơ chế hoạt động của chứng chỉ SSL/TLS. <br>&emsp; + Tìm hiểu khái niệm cân bằng tải (Load Balancing) và cách ALB phân phối lưu lượng truy cập giữa nhiều máy chủ EC2. | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html> |
| 3 | - **Tìm hiểu tổng quan về AWS Lambda:** <br>&emsp; + Làm quen với khái niệm Serverless và cách AWS Lambda thực thi mã nguồn theo sự kiện mà không cần quản lý server. <br>&emsp; + **Thực hành:** Tạo thử một Lambda function đơn giản trên Console và kiểm tra kết quả chạy qua log. | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/welcome.html> |
| 4 | - **Hoạt động hỗ trợ & Tìm hiểu Amazon SNS, SQS:** <br>&emsp; + Tham gia hỗ trợ dọn dẹp, sắp xếp phòng học tại đơn vị thực tập (14/10). <br>&emsp; + Tìm hiểu khái niệm hàng đợi tin nhắn với Amazon SQS và cơ chế gửi thông báo đẩy (Pub/Sub) với Amazon SNS. | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html> <br> <https://docs.aws.amazon.com/sns/latest/dg/welcome.html> |
| 5 | - **Tìm hiểu Amazon EventBridge & So sánh mô hình sự kiện:** <br>&emsp; + Tìm hiểu cách Amazon EventBridge định tuyến sự kiện giữa các dịch vụ AWS và thiết lập lịch chạy tự động (Cron/Schedule). <br>&emsp; + Phân biệt trường hợp sử dụng cơ bản giữa SQS, SNS và EventBridge trong kiến trúc ứng dụng. | 15/10/2026 | 15/10/2026 | <https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html> |
| 6 | - **Hoàn thiện ý tưởng dự án nhóm (Brainstorm):** <br>&emsp; + Thảo luận cùng các thành viên trong nhóm để chốt đề tài và phạm vi chức năng của dự án. <br>&emsp; + Phác thảo danh sách các dịch vụ AWS cơ bản dự kiến sẽ áp dụng vào kiến trúc hệ thống. | 16/10/2026 | 16/10/2026 | |

### Kết quả đạt được tuần 5:

- **Hiểu rõ cơ chế cân bằng tải và bảo mật truyền tải:** Nắm được nguyên lý hoạt động của HTTP/HTTPS cũng như vai trò của Application Load Balancer trong việc điều hướng request và tăng tính sẵn sàng cho ứng dụng web.
- **Bước đầu tiếp cận Serverless với AWS Lambda:** Hiểu được lợi ích của việc chạy code không cần duy trì máy chủ liên tục và tự tay tạo, chạy thử nghiệm được một hàm Lambda cơ bản.
- **Phân biệt được nhóm dịch vụ tích hợp ứng dụng (SNS, SQS, EventBridge):** Nắm được bức tranh tổng quan về cách các thành phần trong hệ thống giao tiếp bất đồng bộ với nhau (hàng đợi SQS, gửi thông báo SNS và bắt sự kiện EventBridge) để giảm sự phụ thuộc trực tiếp giữa các dịch vụ.
- **Chốt được định hướng cho dự án nhóm:** Hoàn thành buổi brainstorm cùng nhóm, thống nhất được bài toán thực tế cần giải quyết và danh sách các dịch vụ AWS nền tảng sẽ triển khai trong các tuần tiếp theo.