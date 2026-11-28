---
title: "Event 1 - The Thinking Behind Building the Bot"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch: The Thinking Behind Building the Bot

Buổi talkshow **The Thinking Behind Building the Bot** do **CMC Global** phối hợp cùng cộng đồng **VietAWS** tổ chức mang đến góc nhìn thực tế về cách thiết kế và vận hành **AI Agent**: từ tư duy giải quyết bài toán lập trình, ứng dụng trong quy trình doanh nghiệp cho đến việc kiểm soát ranh giới trao quyền cho bot.

---

### 1. Thông tin chung

| Mục | Thông tin chi tiết |
| :--- | :--- |
| **Tên sự kiện** | Talkshow: The Thinking Behind Building the Bot — CMC Global × VietAWS |
| **Ngày tổ chức** | Thứ Bảy, ngày 26/09/2026 |
| **Thời gian** | 09:00 – 12:00 (UTC+7) |
| **Địa điểm** | Tầng 26, Tòa nhà Bitexco Financial Tower, số 02 đường Hải Triều, Phường Sài Gòn, TP. Hồ Chí Minh |
| **Đơn vị tổ chức** | CMC Global × VietAWS |
| **Vai trò tham gia** | Người tham dự |
| **Diễn giả tiêu biểu** | - **Anh Bùi Nhật Trường** – Technical Leader, CMC Global <br> - **Anh Nguyễn Gia Hưng** – Head of Solutions Architect, AWS |

---

### 2. Mục tiêu cá nhân khi tham gia

- Hiểu rõ sự khác biệt cốt lõi giữa một chatbot phản hồi văn bản thông thường với một **AI Agent** có khả năng tự chọn công cụ (tool calling) và thực thi chuỗi hành động để hoàn thành mục tiêu.
- Quan sát cách ứng dụng AI Agent vào bài toán phối hợp thực tế giữa đội ngũ Business và Developer làm việc lệch múi giờ.
- Tìm hiểu thể lệ **AI Agent Challenge**, đồng thời lắng nghe chia sẻ về lộ trình kỹ năng Cloud & AI và định hướng nghề nghiệp từ các anh chị đi trước.

---

### 3. Diễn biến & Các nội dung chính của sự kiện

#### 3.1. Lịch trình chương trình

| Thời gian (UTC+7) | Hoạt động | Nội dung chính |
| :--- | :--- | :--- |
| **09:00 – 09:30** | Buildathon Kickoff | Giới thiệu thử thách, mục tiêu, tiêu chí đánh giá và tổng quan về AWS Cloud, GenAI. |
| **09:30 – 09:45** | Ice-breaking | Hoạt động làm quen, kết nối giữa các thành viên tham dự. |
| **09:45 – 10:30** | Talkshow: Building a Career in Cloud & AI | Chia sẻ góc nhìn thực tế từ ngành, kinh nghiệm làm dự án và cơ hội nghề nghiệp. |
| **10:30 – 10:45** | Q&A | Giải đáp trực tiếp các thắc mắc về AWS, GenAI, chứng chỉ và thử thách kỹ thuật. |
| **10:45 – 11:15** | AI Agent Challenge | Trao đổi chuyên sâu về Prompt Engineering, RAG, Knowledge Base và các khái niệm cốt lõi của Agent. |
| **11:15 – 11:20** | Closing Remarks | Tổng kết buổi chia sẻ, giới thiệu tài liệu học tập và hoạt động cộng đồng. |

#### 3.2. Tư duy đằng sau việc xây dựng AI Agent
Phần thảo luận của diễn giả xoáy sâu vào cách một AI Agent tiếp nhận ngữ cảnh, quản lý bộ nhớ, tự quyết định bước xử lý tiếp theo và đóng vai trò như một người đồng đội hỗ trợ lập trình viên. Từ bài toán phát triển phần mềm thực tế tại doanh nghiệp, buổi chia sẻ đặt ra câu hỏi quan trọng: *Đâu là phần việc nên giao cho bot tự xử lý, và hệ thống chỉ nên được trao quyền tự quyết đến mức nào?* Ngoài nội dung kỹ thuật, chương trình còn tạo không gian để sinh viên kết nối trực tiếp, trao đổi và phỏng vấn cùng đại diện doanh nghiệp.

#### 3.3. Demo thực tế: Phối hợp Business – Dev trái múi giờ và QA
Phần ấn tượng nhất với mình là kịch bản demo tình huống đội Business và đội Development làm việc ở hai múi giờ khác nhau:
- Khi đội Dev đã hết giờ làm việc, phía Business tạo một ticket yêu cầu mới để AI Agent tiếp nhận thay.
- Agent tự động phân tích yêu cầu, thực hiện các bước xử lý trong phạm vi cho phép, ghi chú lại toàn bộ tiến độ công việc lẫn các vấn đề phát sinh, sau đó gửi thông báo tổng hợp để Dev nắm bắt ngay khi bắt đầu ca làm việc hôm sau.
- Kịch bản này cho thấy rõ giá trị của Agent trong việc duy trì mạch ngữ cảnh và hỗ trợ làm việc bất đồng bộ (async) giữa các bộ phận.

---

### 4. Bài học cá nhân rút ra

Trước buổi talkshow này, góc nhìn của mình về việc làm AI trong ứng dụng thường khá đơn giản: chỉ cần gọi API của LLM, nhét một đoạn prompt dài vào rồi trả kết quả về cho người dùng là xong. Tuy nhiên, qua những phân tích của anh Bùi Nhật Trường và anh Nguyễn Gia Hưng cùng phần demo thực tế, mình nhận ra sự khác biệt rất lớn giữa việc "làm demo chạy được" với việc "xây dựng một AI Agent vận hành được trong doanh nghiệp":

1. **Thay đổi tư duy từ "Chatbot hỏi đáp" sang "Agent thực thi quy trình":**
   - Khi làm đồ án sinh viên, mình thường chỉ tập trung tối ưu câu trả lời của AI sao cho mượt mà. Nhưng ở môi trường doanh nghiệp (như bài toán phối hợp Business – Dev trái múi giờ), giá trị thật sự của bot nằm ở khả năng **đọc đúng ngữ cảnh ticket, tự chọn đúng công cụ (tool) được cấp phép để xử lý và bàn giao lại trạng thái mạch lạc** cho con người tiếp quản.
   - Mình học được cách thiết kế luồng điều phối rõ ràng: mô hình LLM chỉ đóng vai trò suy luận bước tiếp theo, còn phần code backend của mình mới là nơi trực tiếp thực thi công cụ, kiểm tra kết quả và quyết định điều kiện dừng.

2. **Tách bạch rõ ràng giữa Context, Memory và RAG khi thiết kế hệ thống:**
   - Trước đây mình hay gộp chung mọi thứ vào lịch sử chat hoặc nhồi thẳng vào RAG. Buổi chia sẻ giúp mình phân định rạch ròi 3 lớp dữ liệu này khi thiết kế backend cho AI:
     - **Context:** Chỉ giữ mạch hội thoại ngắn hạn trong phiên làm việc hiện tại.
     - **Memory:** Lưu trạng thái công việc dài hạn (như ticket này đã làm tới bước nào, đang vướng ở đâu, câu hỏi nào còn mở để Dev sáng hôm sau vào xem tiếp).
     - **RAG (Knowledge Base):** Chỉ dùng để truy xuất tài liệu nghiệp vụ chuẩn làm căn cứ trả lời, và bắt buộc phải kiểm soát quyền truy cập dữ liệu theo từng vai trò người dùng.

3. **Không bao giờ phó mặc quyền hạn hệ thống cho AI (Least Privilege & Human-in-the-loop):**
   - Một bài học rất thực tế về mặt kỹ thuật backend là **khả năng suy luận của LLM không thể thay thế cơ chế phân quyền bảo mật**. Nếu cấp cho bot quyền sửa đổi database hay thao tác trên hệ thống mà không có lớp kiểm tra tham số đầu vào (validation) hoặc bước xác nhận từ con người (*Human-in-the-loop*), bot hoàn toàn có thể gây ra sự cố nghiêm trọng khi hiểu nhầm ngữ cảnh.
   - Đồng thời, mình cũng thấy được tầm quan trọng của việc ghi log/trace từng bước suy luận và đo lường độ trễ, chi phí token — đây là những yếu tố sống còn giúp lập trình viên debug được khi bot hành xử lệch kỳ vọng.

---

### 5. Tài liệu tham khảo

- [AWS Documentation – How Amazon Bedrock Agents Work (Orchestration & Execution Loop)](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-how.html)
- [AWS Documentation – Amazon Bedrock Knowledge Bases (RAG)](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [AWS Documentation – Enable Session Memory in Amazon Bedrock Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-memory.html)
- [AWS Documentation – User Confirmation for Action Groups (Human-in-the-Loop)](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-action-confirm.html)
- [AWS Documentation – Monitor Amazon Bedrock Agents with CloudWatch & Traces](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-monitoring.html)

![Event 1 Participation Photo](/fcj-workshop-NguyenHuyPhong/images/4-event/event1.jpg)