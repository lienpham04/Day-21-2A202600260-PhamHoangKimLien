# Risk Register (Standard) — Medical VLM Copilot
**Founder:** Phạm Hoàng Kim Liên
**Burn Rate:** $15,000 / tháng

## 1. Risk Register Table

| Risk ID | Type | Description (If-Then-Leading to) | L (1-5) | I (1-5) | Score | Priority |
|---|---|---|---|---|---|---|
| **R1** | **Vendor** | **If** OpenAI siết Rate Limit đột ngột hoặc cấm Medical Data, **then** app không sinh được báo cáo cho bác sĩ, **leading to** mất niềm tin khách hàng + chi phí chuyển đổi gấp ($30k) = **2 tháng runway**. | 3 | 4 | **12** | Watch |
| **R2** | **Customer** | **If** AI bịa ra dấu hiệu bệnh lý (Hallucination) khiến bác sĩ ký duyệt sai, **then** xảy ra sự cố y khoa nghiêm trọng/kiện tụng, **leading to** $150k bồi thường/pháp lý = **10 tháng runway (Death)**. | 2 | 5 | **10** | **KILL ZONE** |
| **R3** | **Founder** | **If** Founder/Tech Lead bị ốm/vắng mặt 1 tuần khi bệnh viện nâng cấp hệ thống PACS, **then** kết nối DICOM Gateway bị ngắt, **leading to** ngừng dịch vụ 7 ngày + mất hợp đồng pilot ($15k) = **1 tháng runway**. | 4 | 2 | **8** | Mitigate |

---

## 2. Kill Zone Analysis
**R2 (Customer-facing AI Risk) - Hallucination in Clinical Reports:**
Mặc dù Likelihood (Khả năng xảy ra) là 2 (do bác sĩ là người ký cuối), nhưng Impact là 5 (Chết dự án). 
- **Mitigation:** Triển khai cơ chế "Confidence Check". Nếu model score < 85%, AI phải in đậm cảnh báo: "DẤU HIỆU NGHI VẤN - CẦN KIỂM TRA LẠI".
- **Cost:** $0 (Prompt engineering).

---

## 3. Runway Conversion Table
*Dựa trên burn rate $15k/tháng:*
- Impact 1 (< $15k): < 1 tháng runway.
- Impact 2 ($15k - $30k): 1-2 tháng runway.
- Impact 3 ($45k): 3 tháng runway.
- Impact 4 ($45k - $90k): 3-6 tháng runway.
- Impact 5 (> $90k): > 6 tháng runway.
