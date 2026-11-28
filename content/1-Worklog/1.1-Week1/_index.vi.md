---
title: "Worklog Tuần 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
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

### Mục tiêu tuần 1:

- Làm quen với môi trường thực tập tại First Cloud AI Journey (FCAJ) và nắm bắt lộ trình học tập cơ bản.
- Khởi tạo thành công tài khoản AWS cá nhân và tận dụng các gói tín dụng (credits) hỗ trợ học tập.
- Thiết lập các lớp bảo mật cơ bản ban đầu cho tài khoản (IAM), thiết lập cảnh báo chi phí (AWS Budgets) và ghi nhật ký hoạt động (CloudTrail) để tránh phát sinh chi phí ngoài ý muốn.
- Cài đặt và cấu hình công cụ dòng lệnh AWS CLI trên máy tính cá nhân để phục vụ cho các bài thực hành sau này.
- Tìm hiểu tổng quan về các gói hỗ trợ kỹ thuật của AWS (AWS Support Plans).

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Khởi tạo tài khoản AWS:** <br>&emsp; + Đăng ký và kích hoạt tài khoản AWS mới. <br>&emsp; + Hoàn thành đầy đủ 5 nhiệm vụ làm quen ban đầu để nhận gói $100 AWS Credits phục vụ thực hành. | 14/09/2026 | 14/09/2026 | <https://aws.amazon.com/> |
| 3 | - **Quản lý danh tính và phân quyền (IAM):** <br>&emsp; + Tìm hiểu sự khác biệt giữa tài khoản Root và IAM User. <br>&emsp; + Tạo tài khoản IAM User riêng để sử dụng cho các tác vụ hằng ngày thay vì dùng Root user. <br>&emsp; + Cấp quyền truy cập (Permissions/Policies) phù hợp cho IAM User vừa tạo. | 15/09/2026 | 15/09/2026 | <https://000002.awsstudygroup.com/> |
| 4 | - **Quản lý chi phí và giám sát tài khoản:** <br>&emsp; + Tìm hiểu và thiết lập AWS Budgets để theo dõi và nhận cảnh báo chi phí hằng ngày. <br>&emsp; + Kích hoạt AWS CloudTrail ở mức cơ bản để ghi lại lịch sử các thao tác quản trị và lời gọi API trên tài khoản. | 16/09/2026 | 16/09/2026 | <https://000007.awsstudygroup.com/> <br> <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html> |
| 5 | - **Cài đặt và cấu hình AWS CLI:** <br>&emsp; + Tìm hiểu cách tương tác với dịch vụ AWS thông qua giao diện dòng lệnh. <br>&emsp; + Tải, cài đặt AWS CLI trên máy cá nhân và cấu hình thông tin xác thực (Access Key, Secret Key, Region) bằng tài khoản IAM đã tạo. | 17/09/2026 | 17/09/2026 | <https://docs.aws.amazon.com/streams/latest/dev/setup-awscli.html> |
| 6 | - **Tìm hiểu về AWS Support:** <br>&emsp; + Nghiên cứu các gói hỗ trợ của AWS (Basic, Developer, Business, Enterprise). <br>&emsp; + Tìm hiểu quy trình gửi yêu cầu hỗ trợ (Support Ticket) và các kênh xử lý sự cố khi vận hành hệ thống. | 18/09/2026 | 18/09/2026 | <https://000009.awsstudygroup.com/1-support-plans/> |

### Kết quả đạt được tuần 1:

- **Hoàn tất thiết lập tài khoản an toàn:** Đã tạo thành công tài khoản AWS, nhận đủ $100 credits hỗ trợ thực hành và nắm được nguyên tắc bảo mật cốt lõi là không sử dụng tài khoản Root cho các thao tác thường ngày. Thay vào đó, đã tạo và sử dụng IAM User riêng với các quyền hạn được phân chia rõ ràng.
- **Chủ động kiểm soát ngân sách và theo dõi hệ thống:** Biết cách thiết lập ngưỡng cảnh báo chi phí qua AWS Budgets để phòng tránh rủi ro phát sinh phí ngoài ý muốn trong quá trình học tập. Đồng thời hiểu được vai trò của AWS CloudTrail trong việc lưu vết lịch sử thao tác trên tài khoản.
- **Làm chủ công cụ làm việc cơ bản:** Đã cài đặt thành công AWS CLI trên máy tính cá nhân và kết nối được với tài khoản AWS thông qua bộ khóa xác thực của IAM User, tạo tiền đề để thực hành quản lý tài nguyên nhanh chóng bằng dòng lệnh ở các tuần tiếp theo.
- **Hiểu rõ cơ chế hỗ trợ từ AWS:** Nắm được sự khác biệt về quyền lợi, thời gian phản hồi và chi phí giữa các gói AWS Support, biết cách tạo yêu cầu hỗ trợ kỹ thuật hoặc hỗ trợ thanh toán khi gặp sự cố trong quá trình sử dụng dịch vụ.