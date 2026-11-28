---
title: "Event 2 - AWS Cloud Day and AI"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch: AWS Cloud Day and AI

**AWS Cloud Day and AI** là sự kiện quy mô lớn kết nối tư duy thiết kế kiến trúc Cloud, hiện đại hóa nền tảng dữ liệu và ứng dụng **Agentic AI** vào các bài toán thực tế của doanh nghiệp. Nội dung dưới đây tổng hợp lại góc nhìn kỹ thuật từ phần Keynote cùng các phiên thảo luận chuyên sâu xoay quanh việc xây dựng hệ thống AI đáng tin cậy, có kiểm soát và mang lại hiệu quả vận hành rõ ràng.

---

### 1. Thông tin chung

| Mục | Thông tin chi tiết |
| :--- | :--- |
| **Tên sự kiện** | AWS Cloud Day and AI |
| **Ngày tổ chức** | Thứ Ba, ngày 29/09/2026 |
| **Thời gian** | 09:00 – 17:00 (UTC+7) |
| **Địa điểm** | Tầng 26, Tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh |
| **Vai trò tham gia** | Người tham dự |

---

### 2. Mục tiêu cá nhân khi tham gia

- Tìm hiểu mối liên hệ chặt chẽ giữa đặc điểm thực tế của từng workload, tư duy kiến trúc hệ thống và khả năng chịu lỗi khi vận hành.
- Quan sát cách nền tảng dữ liệu hiện đại, kiến trúc AI Agent và quy trình phát triển phần mềm có AI hỗ trợ (AI-native SDLC) kết hợp trong toàn bộ vòng đời ứng dụng.
- Rút kinh nghiệm từ các bài toán triển khai thật của doanh nghiệp về độ tin cậy, bảo mật, tối ưu chi phí và vai trò chịu trách nhiệm của kỹ sư.

---

### 3. Diễn giả tiêu biểu

Chương trình quy tụ phần Keynote đặc biệt cùng 39 phiên chia sẻ chuyên môn từ đội ngũ chuyên gia AWS và các doanh nghiệp công nghệ, tài chính lớn:

| Đơn vị / Nhóm | Diễn giả và vai trò |
| :--- | :--- |
| **Amazon / Keynote** | **Dr. Werner Vogels** – Chief Technology Officer and Vice President, Amazon (Keynote) |
| **AWS – Solutions Architects** | Phuc Nguyen, Diep Nguyen Hoang, Dzung Ha, Khoi Phan, Quan Phuong, Trung Nguyen, Thanh Dang, Taiki Dang, Hien |
| **AWS – Senior / Specialist Solutions Architects** | Thi Nguyen, Lai Trung Hieu, Huy Tran (Senior Solutions Architect); Trung Tri Nguyen (Analytics Specialist Solutions Architect); Toan Huynh (Specialist Solutions Architect) |
| **AWS – Customer / Account Management** | Hung Hoang, Linh Pham (Senior Customer Solutions Manager); Luu Thuy Linh (Account Manager); Tan Huynh, Trung Nguyen (Technical Account Manager) |
| **AWS Professional Services** | Thanh Nguyen – Senior Delivery Consultant |
| **VPBank** | Thai Hong Pham – Head of Enterprise Data Architect; Yen Trinh – Application Platform Engineer |
| **Techcom Securities (TCBS)** | Đoàn Thế Long – Senior Manager, Software Engineering |
| **Vietnam International Bank (VIB)** | Tuan Le – Head of AI Center; Hoang Nguyen – AWS Cloud Engineer |
| **TechX Corporation** | Ngô Mạnh Hà – CEO |
| **Techcom Life** | Pham Tan Anh Khoa – Head of Technology Governance & Delivery; Vu Quang Tam – Project Manager, AI Initiatives |
| **G-AsiaPacific Vietnam** | Vo Xuan Minh Tuan – Senior Solutions Architect; Phạm Thị Hồng Hạnh – Cloud Consultant |
| **FCAJ** | Phuong Nguyen Huu – Cloud Engineering; Bui Huy Hoang – Data Engineer |
| **VinUni** | Nguyen Duc Manh – AI Researcher |
| **Canon Vietnam** | Dinh Ngoc Hieu – System Administrator |
| **SoftwareOne Việt Nam** | Nguyen Huu Toan – Solution Architect |
| **eCloudvalley** | Vu Gia Khanh – Solution Architect Lead |
| **Cloud Kinetics** | Dung Luong Tien – Cloud Engineer |
| **Katalon** | Vu Bui – Technical Director |
| **NTQ Solution** | Phạm Minh Quang – DevOps Engineer |
| **Renova Cloud** | Nguyễn Thái Bình – Head of DevOps |
| **Datadog** | Bang Truong – Sales Engineer |
| **Vingroup** | Kha Văn – Cloud Infrastructure Security Specialist |
| **GoTymeX** | Nguyễn Trung Trực – Senior Platform Engineer; Huỳnh Văn Toán – Platform Lead |

---

### 4. Nội dung trọng tâm của chương trình

#### 4.1. Keynote: Tư duy hệ thống và hình mẫu "Renaissance Developer" (Dr. Werner Vogels)
- **Chọn kiến trúc xuất phát từ hành vi sử dụng thực tế:** Qua câu chuyện về sự cố cơ sở dữ liệu quy mô lớn tại Amazon, bài chia sẻ chỉ ra giới hạn của việc cố ép một công nghệ duy nhất phục vụ mọi kiểu truy cập. Tra cứu key-value đơn giản và xử lý giao dịch quan hệ phức tạp có bản chất hoàn toàn khác nhau — chính sự phân tích này đã khai sinh ra tư duy thiết kế Dynamo. Vì vậy, việc chọn data store phải dựa trên mẫu truy vấn (access pattern), độ nhất quán, quy mô và cách hệ thống phản ứng khi gặp lỗi.
- **Thiết kế và đo lường với giả định luôn có sự cố:** Các chỉ số trung bình thường che khuất những request chậm bất thường (*Tail latency*). Chỉ số **P99.9** (ngưỡng độ trễ bao phủ 99,9% request) mang ý nghĩa khác hoàn toàn với tỷ lệ sẵn sàng (availability). Việc cô lập vùng lỗi, kiểm thử failover, chuẩn bị quy trình khôi phục và tổ chức diễn tập **GameDay** giúp biến giả định chịu lỗi thành năng lực được kiểm chứng thực tế.
- **Năng lực của kỹ sư vượt ra ngoài việc sinh mã:** Khái niệm **Renaissance Developer** mô tả người kỹ sư hội tụ sự tò mò, tư duy hệ thống, tinh thần làm chủ (*ownership*), chuyên môn hình chữ T và kỹ năng giao tiếp. Khi AI hỗ trợ viết code nhanh hơn, kỹ sư vẫn phải là người hiểu bài toán nghiệp vụ, giải thích được các đánh đổi kiến trúc (trade-offs), kiểm chứng tính đúng đắn/bảo mật của mã nguồn do AI sinh ra và chịu trách nhiệm cuối cùng cho mọi thay đổi lên production.

#### 4.2. Các chuyên đề kỹ thuật nổi bật
1. **Nền tảng dữ liệu sẵn sàng cho AI và phân tích doanh nghiệp:**
   - Case study từ **VPBank** chia sẻ hành trình hợp nhất hơn 600 TB dữ liệu từ các kho cũ lên **Amazon Redshift**, kết hợp mô hình lakehouse để chia sẻ dữ liệu giữa nhiều bộ phận mà vẫn kiểm soát tốt việc sao chép, hiệu năng và quản trị (governance).
   - Các phiên khác nhấn mạnh vai trò của **Amazon S3**, **Apache Iceberg** và open catalog trong việc đảm bảo độ tươi mới, nguồn gốc (lineage), chất lượng và phân quyền dữ liệu trước khi đưa vào làm căn cứ suy luận cho AI Agent.
2. **AI-native SDLC và kiểm chứng chất lượng độc lập:**
   - **TCBS** chia sẻ kinh nghiệm ứng dụng **Kiro** và quy trình **AI-DLC**, giúp rút ngắn 26% thời gian phát triển thông qua việc đưa AI tham gia xuyên suốt từ khâu phân tích yêu cầu, thiết kế, kiểm thử đến viết tài liệu thay vì chỉ đo bằng số dòng code tạo ra.
   - Phương pháp *Spec-driven development* giúp làm rõ tiêu chí nghiệm thu ngay từ đầu; song song đó, chia sẻ từ **Katalon** nhấn mạnh sự cần thiết của việc kiểm chứng độc lập các đầu ra do AI tạo ra và lưu vết bằng chứng kiểm thử.
3. **Kiến trúc Agent, Framework và dịch vụ vận hành:**
   - Phân tích sự phối hợp giữa các framework điều phối (**Strands**, **LangGraph**) và dịch vụ quản lý vận hành (**Bedrock AgentCore**) để xử lý vòng lặp ReAct, quản lý state, memory, observability và gọi công cụ qua giao thức **MCP**. Việc bổ sung thêm agent hay tool luôn đi kèm đánh đổi về độ trễ và độ phức tạp điều phối.
   - Ứng dụng MCP và Knowledge Server trực tiếp trên codebase giúp cung cấp tài liệu hướng dẫn AWS và đồ thị phụ thuộc (dependency graph) cho trợ lý lập trình, hỗ trợ đánh giá phạm vi ảnh hưởng trước khi sửa code.
4. **GitOps, Platform Engineering và hiện đại hóa hạ tầng:**
   - Case **Vinamilk** kết hợp AI hỗ trợ hạ tầng cùng quy trình GitOps trên **EKS**, **Argo CD**, đi kèm cơ chế cấp quyền tạm thời và bước phê duyệt của con người; các phiên IaC nhấn mạnh việc review mã Terraform/OpenTofu qua Pull Request và xử lý sai lệch cấu hình (*configuration drift*).
   - Lộ trình chuyển đổi hệ thống NestJS/Angular từ EC2/PM2 sang EKS với **FluxCD** cho thấy lợi ích của việc lấy Git làm nguồn cấu hình chuẩn và rollback nhanh bằng `git revert`. Mô hình Internal Developer Platform (IDP) kết hợp **Backstage, Crossplane, Terragrunt** giúp chuẩn hóa việc cấp phát hạ tầng đa tài khoản. Ngoài ra, **EKS Hybrid Nodes** và **AWS Transform** hỗ trợ lộ trình container hóa và hiện đại hóa hệ thống SQL Server/.NET theo từng giai đoạn.
5. **Bảo mật, danh tính workload và tự chủ có kiểm soát:**
   - Nhấn mạnh việc loại bỏ static access key bằng cơ chế định danh workload qua **IAM**, **STS** (phiên ngắn hạn) và áp dụng nguyên tắc *Least Privilege*.
   - Áp dụng phòng thủ nhiều lớp (*Defense in depth*): phạm vi quyền hạn của AI Agent chỉ được mở rộng dựa trên bằng chứng kiểm chứng, thẩm quyền nghiệp vụ rõ ràng và cơ chế con người phê duyệt. Các phiên về Landing Zone cho DevOps Agent và **AWS Security Agent** đề cập đến việc kiểm soát quyền đọc hạ tầng, tuân thủ và kiểm thử bảo mật tự động theo yêu cầu.
6. **Kiểm soát chi phí và Observability cho GenAI:**
   - Các phiên về kiểm soát chi phí **Amazon Bedrock** và *model routing* chỉ ra các nguyên nhân gây đội chi phí như prompt quá dài, vòng lặp agent chạy lặp lại hoặc dùng model quá mạnh cho tác vụ đơn giản; từ đó đề xuất gắn giám sát với ngưỡng giới hạn và cơ chế ngắt khẩn cấp (*kill switch*) gần thời gian thực.
   - Bên cạnh 4 chỉ số giám sát kinh điển (*latency, errors, traffic, saturation*), hệ thống GenAI cần đo thêm chi phí, độ an toàn và chất lượng câu trả lời. Tương tự, phiên **S3 Storage Tiering** lưu ý việc chọn lớp lưu trữ rẻ hơn phải cân đối với tần suất truy cập và tốc độ khôi phục.
7. **Ứng dụng nghiệp vụ và vận hành dựa trên bằng chứng:**
   - **Techcom Life** chia sẻ mô hình bảo hiểm cloud-native; các phiên về **Amazon Quick Suite** và Enterprise Knowledge Hub minh họa cách kết nối nguồn dữ liệu phân mảnh với quy trình hành động có kiểm soát.
   - Bài toán phát hiện gian lận kết hợp **Iceberg/Athena**, cơ sở dữ liệu đồ thị **Amazon Neptune**, **XGBoost** và **GraphRAG** để truy vết mạng lưới liên kết bất thường; trong sản xuất, dữ liệu từ SCADA, Historian và MES được hợp nhất thành Industrial Data Fabric.
   - Quy trình điều tra sự cố tại **GoTymeX** ứng dụng **AWS DevOps Agent** để liên kết APM trace, metric từ **Datadog** và tín hiệu hạ tầng; giải pháp Xora của **TechX** kết nối ngữ cảnh sự cố với quy trình khôi phục có con người kiểm soát và xác minh sau xử lý.

---

### 5. Bài học cá nhân rút ra

Tham dự trọn vẹn một ngày sự kiện với nhiều góc nhìn từ cả lãnh đạo kỹ thuật toàn cầu lẫn các đội ngũ kỹ sư đang vận hành hệ thống lớn tại Việt Nam giúp mình thay đổi rất nhiều cách tiếp cận khi học và làm dự án Cloud:

1. **Tư duy bắt đầu từ bài toán và đặc điểm dữ liệu, không chạy theo công nghệ:**
   - Khi làm đồ án sinh viên, mình thường có thói quen chọn sẵn một bộ công nghệ quen thuộc (ví dụ cứ có dữ liệu là đẩy hết vào một database quan hệ duy nhất, hoặc cứ có AI là gọi model lớn nhất) rồi mới ép bài toán chạy theo. Phần Keynote của Dr. Werner Vogels giúp mình nhận ra phải làm ngược lại: phân tích kỹ kiểu truy vấn, tần suất đọc/ghi, yêu cầu độ trễ (đặc biệt là các request chậm ở mức P99) và chi phí trước khi chốt dịch vụ lưu trữ hay mô hình AI.

2. **Code chạy được trên máy chưa phải là sẵn sàng cho thực tế (Production Readiness):**
   - Trước đây mình đánh giá tiến độ dự án chủ yếu qua việc tính năng đã chạy xong hay chưa. Qua các phiên chia sẻ về GitOps, Observability và GameDay, mình hiểu rằng một hệ thống chỉ thực sự hoàn thiện khi có cơ chế giám sát log/metric rõ ràng, biết trước điều gì sẽ xảy ra nếu một thành phần gặp sự cố, có phương án rollback nhanh (như qua Git revert) và kiểm soát chặt chẽ chi phí vận hành.

3. **Giữ vai trò làm chủ (Ownership) khi sử dụng AI hỗ trợ lập trình:**
   - Các công cụ AI coding assistant giúp mình viết code, dựng cấu hình Terraform hay viết test nhanh hơn rất nhiều, nhưng chia sẻ từ TCBS, Katalon và thông điệp *Renaissance Developer* nhắc nhở mình không được phép ỷ lại. Mình vẫn phải đọc hiểu từng dòng cấu hình, kiểm tra kỹ các lỗ hổng phân quyền IAM/Security Group và tự viết test kiểm chứng độc lập vì chính lập trình viên mới là người chịu trách nhiệm cho chất lượng cuối cùng của hệ thống.

4. **Tự chủ của AI Agent luôn phải đi kèm ranh giới kiểm soát của con người:**
   - Dù trong quy trình tự động hóa vận hành (DevOps Agent) hay hỗ trợ nghiệp vụ, AI chỉ nên đóng vai trò tổng hợp ngữ cảnh, phân tích nguyên nhân và đề xuất phương án. Mọi thao tác chạm tới dữ liệu thật hoặc hạ tầng production đều bắt buộc phải đi qua lớp xác thực danh tính ngắn hạn (STS/IAM Least Privilege) và có bước xác nhận từ con người.

---

### 6. Tài liệu tham khảo

- [AWS Well-Architected Framework – Operational Excellence & Reliability Pillars](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Documentation – Amazon Bedrock AgentCore Overview](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html)
- [AWS Documentation – Amazon Redshift & Data Lakehouse Architecture](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html)
- [AWS Documentation – Security Best Practices in IAM (Temporary Credentials & Least Privilege)](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS Architecture Blog – Cost Optimization & Model Routing Strategies on Amazon Bedrock](https://aws.amazon.com/blogs/architecture/)

![Event 2 Participation Photo](/fcj-workshop-NguyenHuyPhong/images/4-event/event2.jpg)