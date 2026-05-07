# Risk Register v2 (AI-Augmented) — Medical VLM Copilot
**Founder:** Phạm Hoàng Kim Liên | **Burn Rate:** $15,000/mo

## 1. Top 10 Risks (Comprehensive)

| ID | Risk Name | Type | If (Cause) / Then (Event) | Leading to (Impact in Months) | L (1-5) | I (1-5) | Mitigation Plan |
|---|---|---|---|---|---|---|---|
| **R1** | **DICOM Data Breach** | **Regulatory** | Bác sĩ paste dữ liệu bệnh nhân vào Public LLM -> Rò rỉ thông tin y khoa nhạy cảm. | **10 mo (Death)** | 3 | 5 | Setup NextDNS block public chat + Onboarding 1-1 về an toàn dữ liệu. |
| **R2** | **AI Hallucination** | **Customer** | AI bịa triệu chứng khiến bác sĩ ký duyệt sai -> Tai nạn y khoa/kiện tụng. | **8 mo (Survival)** | 2 | 5 | Confidence threshold (85%) + Highlighting "Dấu hiệu nghi vấn" trên ảnh. |
| **R3** | **OpenAI Rate Limit** | **Vendor** | OpenAI siết giới hạn API đột ngột -> Hệ thống ngưng hoạt động tại bệnh viện. | **3 mo** | 4 | 3 | Build LLM Abstraction layer; sẵn sàng switch sang Claude/Gemini trong 24h. |
| **R4** | **Founder Bandwidth** | **Founder** | Founder ốm/vắng mặt 1 tuần -> Mất kết nối DICOM Gateway bệnh viện không ai fix. | **1.5 mo** | 3 | 2 | Viết tài liệu "Troubleshoot DICOM" cho 1 Dev khác trong team dự phòng. |
| **R5** | **HIPAA/VN Decree 13** | **Regulatory** | Nhà chức trách kiểm tra và phát hiện dữ liệu lưu trữ cloud quốc tế chưa xin phép. | **6 mo** | 2 | 4 | Triển khai Hybrid-cloud (Dữ liệu định danh lưu Local, dữ liệu ẩn danh mới đưa lên AI). |
| **R6** | **RAG Knowledge Decay** | **Tech/Vendor** | Model update khiến vector embedding cũ không còn khớp -> AI "ngu" đi đột ngột. | **2 mo** | 3 | 2 | Versioning Vector DB; chạy Evaluation script hàng tuần so sánh output mới/cũ. |
| **R7** | **PACS Integration Fail** | **Vendor** | Bệnh viện nâng cấp phần mềm PACS khiến API hiện tại bị ngắt kết nối. | **3 mo** | 3 | 3 | Xây dựng tính năng "Manual DICOM Upload" như một phương án dự phòng (Plan B). |
| **R8** | **Prompt Injection** | **Reputational** | User cố tình hack chatbot để AI nói bậy hoặc chửi công ty/bác sĩ. | **1 mo** | 2 | 1 | Sử dụng System Prompt chặt chẽ + Guardrails chặn từ khóa nhạy cảm. |
| **R9** | **Vendor Pricing Hike** | **Vendor** | Chi phí API tăng 3x khiến Unit Economics bị âm (CAC > LTV). | **4 mo** | 2 | 3 | Caching các ca chẩn đoán phổ thông; nghiên cứu Fine-tune Small Model (Llama 3). |
| **R10** | **Auth Provider Down** | **Vendor** | Clerk/Auth0 sập -> Bác sĩ không vào được hệ thống để đọc ảnh. | **1 mo** | 2 | 2 | Implement cơ chế bypass khẩn cấp dựa trên IP nội bộ bệnh viện (Emergency Access). |

---

## 2. Kill Zone Mitigation (Top 3)

### R1 & R5: Data Privacy & Regulatory Compliance (Score 15+)
- **Action:** Mua gói OpenAI Enterprise để có cam kết không dùng data để train. Thiết lập NextDNS chặn toàn bộ Chatbot cá nhân trong mạng bệnh viện.
- **Cost:** $170/tháng.

### R2: AI Hallucination (Score 10+)
- **Action:** Triển khai "Verification Prompt" (AI tự check lại kết quả của chính mình trước khi in ra). Yêu cầu bác sĩ click "Confirm" vào từng dòng chẩn đoán.
- **Cost:** $0 (Engineering).

### R3: Vendor Dependency (Score 12)
- **Action:** Đã code sẵn Adapter cho Anthropic Claude. Chỉ cần đổi API Key trong file `.env` là hệ thống chạy tiếp.
- **Cost:** 1 ngày dev (Đã xong).

---

## 3. Reflection (AI Augmentation)
- **AI-found risks I missed:** **R6 (RAG Knowledge Decay)** và **R10 (Auth Provider Down)**. Tôi thường chỉ tập trung vào model AI mà quên mất các hạ tầng phụ trợ như Auth hay sự ổn định của Vector DB khi model update.
- **Runway Impact:** Việc quy đổi mọi rủi ro về "Tháng Runway" giúp tôi nhận ra rằng sự cố pháp lý (Regulatory) đáng sợ hơn nhiều so với việc AI bị cộng đồng mạng chê cười (Reputational).
