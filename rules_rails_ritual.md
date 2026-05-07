# AI Governance: Rules, Rails & Ritual — Medical VLM Copilot
**Founder:** Phạm Hoàng Kim Liên
**Last Updated:** 07/05/2026

## 1. The Core Risk
**Rủi ro trọng tâm:** Nhân viên y tế/Bác sĩ paste dữ liệu bệnh nhân (DICOM) hoặc bệnh sử nhạy cảm vào ChatGPT Public (Free tier) để tra cứu chẩn đoán -> Vi phạm HIPAA/Nghị định 13 (VN) dẫn đến rò rỉ dữ liệu y khoa và bị thu hồi giấy phép.

---

## 2. RULES (1-Page Notion)
**[Last updated: 07/05/2026 by Founder]**

### ❌ KHÔNG được làm
- **TUYỆT ĐỐI KHÔNG** paste dữ liệu DICOM, kết quả X-quang, hoặc thông tin định danh bệnh nhân (Họ tên, SĐT, MSSV) vào ChatGPT Public, Claude Public hoặc bất kỳ LLM nào không thuộc diện Enterprise của công ty.
- **KHÔNG** chia sẻ API Key của dự án lên GitHub public hoặc các kênh Slack/Zalo không mã hóa.
- **KHÔNG** deploy tính năng AI mới lên môi trường Production mà chưa qua Pre-launch Review của Founder.

### ✅ Được làm (Alternatives)
- **DÙNG** OpenAI Enterprise (Account công ty đã setup - Data không dùng để train). 
  - Login: `ai.medicalvlm.com` (SSO via Google Workspace)
- **DÙNG** Claude for Teams (đã setup cho team phân tích dữ liệu dài).
- **DÙNG** Cursor IDE với mode "Privacy: ON" cho kỹ sư.

### ⚠️ Hậu quả vi phạm
- **Lần 1:** Founder gặp trực tiếp 1-1, lập biên bản ghi nhận sai sót và đào tạo lại về an toàn dữ liệu y tế.
- **Lần 2:** Đình chỉ công tác ngay lập tức (Let go) do vi phạm quy định về bảo mật dữ liệu y khoa (Critical compliance).

---

## 3. RAILS (Tech Stack < $500/mo)

| Mục tiêu | Công cụ (Vendor) | Chi phí |
|---|---|---|
| **Chặn truy cập LLM Public** | **NextDNS** (DNS filtering block chat.openai.com/claude.ai) | $20/tháng |
| **Enterprise LLM (No training)** | **OpenAI Team Tier** (5 users x $30) | $150/tháng |
| **Log mọi LLM Prompt/Response** | **Helicone.ai** (Free tier 100k req/mo) | $0 |
| **Chặn API Key vào Git** | **git-secrets** (OSS) | $0 |
| **Audit truy cập dữ liệu** | **Google Workspace Business Plus** (Audit logs) | $90/tháng |
| **TỔNG CỘNG** | | **$260/tháng** |

---

## 4. RITUAL (Behavioral Change)

| Ritual | Tần suất | Câu hỏi Founder sẽ hỏi |
|---|---|---|
| **Friday 30' Risk Review** | Chiều thứ 6 hàng tuần | "Tuần này AI nháp báo cáo có ca nào bị sai kiến thức y khoa trầm trọng hoặc bị bác sĩ complain là 'bịa' không?" |
| **Customer Friday Call** | 10h sáng thứ 6 | "Chào bác sĩ, tuần qua AI có bao giờ đề xuất thông tin nào khiến bác sĩ thấy 'ghê' vì sai quá không? Lúc đó bác sĩ xử lý thế nào?" |
| **Onboarding Chat (15')** | Day 1 | "Em có biết là chỉ cần 1 ca paste ảnh bệnh nhân lên ChatGPT public là công ty mình có thể bị đóng cửa ngay lập tức không?" |

---
**Cam kết của Founder:** "Tôi (Liên) sẽ trực tiếp cập nhật và kiểm soát Rules này. Governance là để chúng ta dám scale nhanh mà không sợ chết."
