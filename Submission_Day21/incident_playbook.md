# Founder Always-on-call Playbook — Medical VLM Copilot
**Incident Commander:** Phạm Hoàng Kim Liên (Founder)

---

## 1. Tình huống giả định (The Crisis)
**9h30 Sáng:** Một bác sĩ tại bệnh viện Vinmec đăng bài lên Group "Bác sĩ CĐHA Việt Nam" (50k members) screenshot AI của chúng ta nháp báo cáo sai hoàn toàn một ca gãy xương phức tạp (AI ghi là bình thường). Bài viết đang viral với 200 share trong 30 phút.

---

## 2. 30 Phút đầu - 3 Quyết định

### Quyết định 1: VERIFY (0-5 Phút)
- **Hành động:** Mở ngay Dashboard **Helicone.ai** (Log hệ thống). 
- **Check:** Tìm Timestamp trùng với screenshot, đối chiếu Prompt và Raw Response của Model.
- **Kết quả:** Xác định đây là lỗi Hallucination thật của AI (không phải ảnh chế).

### Quyết định 2: STOP THE BLEEDING (5-15 Phút)
- **Lựa chọn:** **Soft Kill (Switch to Fallback).**
- **Hành động:** Truy cập GitHub/Vercel, chuyển `ENV_AI_MODE` từ `ACTIVE` sang `FALLBACK_FAQ`. 
- **Lý do:** Vẫn giữ app chạy để bác sĩ nhập liệu DICOM, nhưng tính năng AI Drafting sẽ tạm thời thay bằng: *"AI đang được bảo trì để nâng cấp độ chính xác. Vui lòng soạn thảo thủ công trong lúc này."*
- **Thời gian:** 30 giây deploy.

### Quyết định 3: COMMUNICATE (15-30 Phút)
- **Gửi DM cho bác sĩ đăng bài:** (Theo Founder Voice)
  > "Chào anh/chị, em là Liên - Founder dự án AI. Em vừa trực tiếp check log và xác nhận AI bên em đã nháp sai ca này. Em đã cho tạm dừng tính năng AI ngay lập tức để kiểm tra. Em rất xin lỗi vì trải nghiệm này. Em xin gửi anh/chị $100 voucher (hoặc refund phí tháng này) coi như lời tạ lỗi. Em có thể gọi điện trực tiếp để lắng nghe thêm góp ý của anh/chị được không ạ?"
- **Phát ngôn Public (Facebook Comment/Tweet):**
  > "Chào mọi người, mình là Liên (Founder Medical VLM). Mình đã ghi nhận sự cố AI nháp sai ca X-quang vừa rồi. Hiện mình đã tạm ngắt AI để đội ngũ kỹ thuật rà soát lại prompt. An toàn y khoa là ưu tiên số 1 của bên mình. Cảm ơn các bác sĩ đã góp ý kịp thời. Mình sẽ cập nhật lại trong 24h tới."

---

## 3. Post-Incident (Sau 24h)
- Review lại Prompt Engineering cho ca gãy xương.
- Thêm lớp kiểm tra (Double-check) với model thứ 2 (Gemini Flash) trước khi hiển thị kết quả cho bác sĩ.
- Update Rules & Ritual để tăng cường tần suất audit log ca khó.
