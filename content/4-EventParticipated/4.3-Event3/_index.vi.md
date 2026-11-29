---
title: "Event 3 - Cloud Mastery"
date: 2026-11-14
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch: Cloud Mastery

Sự kiện **Cloud Mastery** tập trung đi sâu vào kiến trúc kỹ thuật và cách đưa các hệ thống **AI Agent** lên môi trường vận hành thực tế (production) một cách có kiểm soát, an toàn và bảo mật. Nội dung buổi chia sẻ xoay quanh bộ dịch vụ **Amazon Bedrock AgentCore**, cơ chế phân quyền tại Gateway, chiến lược xây dựng ngữ cảnh (Context) và điều phối Agent có kiểm soát bằng framework **Strands**.

---

### 1. Thông tin chung

| Mục | Thông tin chi tiết |
| :--- | :--- |
| **Tên sự kiện** | Cloud Mastery |
| **Ngày tổ chức** | Thứ Tư, ngày 14/10/2026 |
| **Thời gian** | 09:00 – 17:00 (UTC+7) |
| **Địa điểm** | Tầng 26, Tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh |
| **Diễn giả** | Phúc Khang, Lâm Anh, Khương Huỳnh, Bảo Nguyên, Khang Dương |
| **Vai trò tham gia** | Người tham dự |

---

### 2. Mục tiêu cá nhân khi tham gia

- Tìm hiểu kiến trúc chi tiết của **Amazon Bedrock AgentCore** để biết cách tách bạch các thành phần hạ tầng vận hành cho AI Agent (runtime, gateway, memory, identity, observability).
- Hiểu cách thiết kế cơ chế xác thực và phân quyền (**Authorization**) khi Agent gọi tới các API, Lambda hoặc MCP Server thông qua AgentCore Gateway.
- Nắm vững tư duy xây dựng ngữ cảnh (**Building Context**) và cách kiểm soát luồng suy luận – hành động của Agent bằng **Strands**.

---

### 3. Nội dung trọng tâm của sự kiện

#### 3.1. Kiến trúc các Core Services trong Amazon Bedrock AgentCore
Buổi chia sẻ hệ thống hóa các thành phần nền tảng giúp vận hành AI Agent ở quy mô doanh nghiệp mà không cần tự xây dựng hạ tầng từ đầu:
- **AgentCore Runtime:** Môi trường thực thi serverless được cách ly theo từng phiên làm việc (*session isolation* trên microVM), hỗ trợ các tác vụ chạy dài (lên tới nhiều giờ), tự động mở rộng (auto-scale) và hỗ trợ giao tiếp đa tác tử (*Agent-to-Agent / A2A*).
- **AgentCore Gateway:** Đóng vai trò cầu nối giúp chuyển đổi các API sẵn có, **AWS Lambda**, đặc tả **OpenAPI/Smithy** hoặc **MCP servers** thành các công cụ (*tools*) chuẩn hóa cho Agent, đồng thời cung cấp điểm kiểm soát truy cập tập trung và định tuyến/fallback giữa các mô hình.
- **AgentCore Memory:** Dịch vụ quản lý cả bộ nhớ ngắn hạn (ngữ cảnh trong phiên) lẫn bộ nhớ dài hạn (ghi nhớ thông tin, sở thích, bản tóm tắt và tri thức xuyên suốt nhiều phiên) mà lập trình viên không phải tự vận hành cơ sở dữ liệu riêng.
- **AgentCore Identity:** Quản lý định danh, xác thực **JWT/OAuth** và ủy quyền truy cập theo nguyên tắc đặc quyền tối thiểu (*Least Privilege*) khi Agent thay mặt người dùng thao tác trên tài nguyên AWS hoặc dịch vụ bên thứ ba.
- **AgentCore Observability:** Thu thập đầy đủ trace, log và metric cho từng bước thực thi của Agent (độ trễ suy luận, lịch sử gọi tool, chi phí và trạng thái), tích hợp trực tiếp với **OpenTelemetry**, **Amazon CloudWatch** và **AWS X-Ray**.

#### 3.2. Authorization in Bedrock AgentCore Gateway
- Khi Agent có khả năng gọi nhiều công cụ khác nhau thông qua MCP hoặc REST API, việc kiểm soát quyền truy cập ở tầng Gateway là yếu tố sống còn.
- Phiên chia sẻ làm rõ luồng xác thực đầu vào (Inbound Auth qua JWT/OAuth) kết hợp với cơ chế ủy quyền đầu ra (Outbound Auth thông qua **AgentCore Identity**), đảm bảo Agent chỉ được phép kích hoạt đúng tool và truy cập đúng phạm vi dữ liệu mà người dùng hiện tại có thẩm quyền.

#### 3.3. Building Context for Agents
- Chất lượng đầu ra của Agent phụ thuộc trực tiếp vào độ chính xác và sự gọn gàng của ngữ cảnh cung cấp cho mô hình.
- Nội dung tập trung vào cách kết hợp linh hoạt giữa ngữ cảnh phiên hiện tại, bộ nhớ dài hạn từ **AgentCore Memory** và tri thức truy xuất ngoài (Knowledge Bases), đồng thời tối ưu dung lượng context để tránh nhiễu thông tin, giảm độ trễ và kiểm soát chi phí token.

#### 3.4. Strands: Controlled Agent Orchestration
- Giới thiệu **Strands** — framework giúp điều phối vòng lặp suy luận và thực thi công cụ của Agent theo hướng có kiểm soát thay vì để mô hình tự do quyết định hoàn toàn.
- Làm rõ cách thiết kế luồng điều phối (*orchestration*), ràng buộc điều kiện thực thi tool, xử lý ngoại lệ và kết hợp kiểm soát của con người khi cần thiết để đảm bảo hành vi của Agent luôn nhất quán và dự đoán được.

---

### 4. Bài học cá nhân rút ra

Qua chuỗi chủ đề kỹ thuật chuyên sâu tại **Cloud Mastery**, mình hình dung rõ ràng hơn bức tranh kiến trúc hoàn chỉnh phía sau một hệ thống AI Agent đạt chuẩn production:

1. **Tách bạch hạ tầng vận hành khỏi logic suy luận của Agent:**
   - Trước đây khi tìm hiểu về Agent, mình thường chỉ nhìn ở góc độ code ứng dụng (viết prompt, khai báo hàm tool trong code). Khi tiếp cận **Bedrock AgentCore**, mình hiểu rằng để chạy thật, hệ thống cần tách riêng từng lớp trách nhiệm: môi trường chạy cô lập theo session (*Runtime*), lớp chuẩn hóa và định tuyến công cụ (*Gateway*), lớp lưu trữ trạng thái (*Memory*) và lớp giám sát (*Observability*). Cách phân tách này rất giống tư duy thiết kế microservices trong phát triển backend truyền thống.

2. **Bảo mật Agent nằm ở tầng Gateway và Identity chứ không nằm ở Prompt:**
   - Một điểm mình tâm đắc ở phần *Authorization in Bedrock AgentCore Gateway* là không thể dùng lời nhắc (prompt) để ngăn Agent gọi nhầm API nhạy cảm. Mọi yêu cầu gọi tool đều phải đi qua cổng kiểm soát tập trung, xác thực danh tính bằng JWT/OAuth và áp dụng đúng nguyên tắc *Least Privilege* tương ứng với quyền của người dùng đang tương tác.

3. **Ngữ cảnh (Context) cần được "kỹ thuật hóa" có chọn lọc:**
   - Nhồi nhét toàn bộ lịch sử trò chuyện hay dữ liệu vào context không giúp Agent thông minh hơn mà chỉ làm tăng độ trễ và chi phí. Việc phân chia rạch ròi giữa ngữ cảnh tức thời và bộ nhớ dài hạn tóm tắt theo phiên (*AgentCore Memory*) giúp hệ thống vừa giữ được sự liền mạch, vừa tối ưu hiệu năng.

4. **Kết hợp sự linh hoạt của LLM với tính kỷ luật của Orchestration (Strands):**
   - Sử dụng **Strands** giúp mình thấy rõ cách cân bằng giữa khả năng suy luận tự động của mô hình với các quy tắc kiểm soát chặt chẽ từ phía lập trình viên. Đặc biệt, việc tích hợp trace từ **OpenTelemetry** và **AWS X-Ray** vào từng bước gọi tool giúp việc debug một luồng Agent trở nên minh bạch y như debug một request API thông thường.

---

### 5. Tài liệu tham khảo

- [AWS Documentation – Amazon Bedrock AgentCore Overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [AWS Documentation – Amazon Bedrock AgentCore Gateway & Authorization](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)
- [AWS Documentation – Amazon Bedrock AgentCore Memory & Identity](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
- [AWS Documentation – Observability for AgentCore with CloudWatch & AWS X-Ray](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
- [Strands Agents SDK Documentation – Controlled Agent Orchestration](https://strandsagents.com/latest/)

![Event 3 Participation Photo](/fcj-workshop-NguyenHuyPhong/images/4-event/event3.jpg)