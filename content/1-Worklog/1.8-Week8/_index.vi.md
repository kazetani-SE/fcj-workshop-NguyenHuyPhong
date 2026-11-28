---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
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

### Mục tiêu tuần 8:

- Tìm hiểu tổng quan về quy trình chuyển đổi hệ thống lên đám mây (AWS Migration) và bộ nguyên tắc thiết kế kiến trúc chuẩn (AWS Well-Architected Framework).
- Rà soát, hoàn thiện sơ đồ kiến trúc của dự án nhóm và đẩy mạnh phát triển các tính năng cốt lõi.
- Nghiên cứu sâu và viết nháp nội dung chính cho bài Blog đầu tiên.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Tìm hiểu AWS Migration:** <br>&emsp; + Tìm hiểu 6 chiến lược chuyển đổi ứng dụng lên cloud (6R: Rehost, Replatform, Refactor...). <br>&emsp; + Làm quen tổng quan với các công cụ hỗ trợ di chuyển dữ liệu và máy chủ như AWS DMS và AWS Application Migration Service. | 02/11/2026 | 02/11/2026 | <https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-readiness/6rs.html> <br> <https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html> |
| 3 | - **AWS Well-Architected & Kiến trúc dự án:** <br>&emsp; + Tìm hiểu 6 trụ cột của AWS Well-Architected Framework (Bảo mật, Độ tin cậy, Tối ưu chi phí...). <br>&emsp; + Đối chiếu và tinh chỉnh lại sơ đồ kiến trúc hệ thống của dự án nhóm cho hợp lý hơn. | 03/11/2026 | 03/11/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |
| 4 | - **Code Project (Phát triển module chính):** <br>&emsp; + Đẩy mạnh lập trình các chức năng trọng tâm của dự án nhóm. <br>&emsp; + Tích hợp luồng xử lý giữa Backend, Frontend và các dịch vụ AWS (S3, RDS). | 04/11/2026 | 04/11/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> |
| 5 | - **Nghiên cứu & Viết nháp Blog 1:** <br>&emsp; + Tìm hiểu chi tiết các tình huống thực tế và cấu hình minh họa cho chủ đề Blog 1. <br>&emsp; + Tiến hành viết nháp phần nội dung lý thuyết và các bước triển khai chính. | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/> |
| 6 | - **Code Project (Kiểm thử tích hợp):** <br>&emsp; + Tiếp tục hoàn thiện các API còn thiếu và xử lý lỗi phát sinh trong quá trình ghép nối các module. <br>&emsp; + Đẩy code và cập nhật tiến độ chung với các thành viên trong nhóm. | 06/11/2026 | 06/11/2026 | <https://docs.github.com/en/pull-requests> |

### Kết quả đạt được tuần 8:

- **Nắm được tư duy thiết kế và chuyển đổi hệ thống:** Hiểu cách đánh giá một hệ thống trước khi đưa lên cloud thông qua chiến lược 6R và biết cách áp dụng các nguyên tắc của Well-Architected Framework vào thực tế bài toán nhóm.
- **Thúc đẩy tiến độ dự án nhóm:** Kiến trúc dự án được chốt rõ ràng hơn, các chức năng cốt lõi đã thành hình và hoạt động ổn định trên môi trường thử nghiệm.
- **Hoàn thành bản nháp nội dung Blog 1:** Đã nghiên cứu xong phần kiến thức trọng tâm và viết được phần lớn nội dung thô cho bài Blog đầu tiên.