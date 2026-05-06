## Dependency 1: OpenAI API (GPT)

**Worst-case**: OpenAI siết rate limit mạnh hoặc tăng giá 5x → hệ thống trả lời chậm hoặc chi phí vượt khả năng chi trả.

**Plan B**:
- Đã thiết kế abstraction layer cho LLM (không gọi trực tiếp OpenAI trong code business logic)
- Chuẩn bị sẵn integration với Anthropic Claude hoặc Google Gemini
- Cache 60–70% câu hỏi lặp lại để giảm call API
- Có thể switch provider trong ≤24h

**Cost**:
- 1–2 tuần dev (~40–60 triệu VND)
- Tăng 20% chi phí API do multi-provider + cache infra

## Dependency 2: AWS (Cloud Infrastructure)

**Worst-case**: AWS region down hoặc account bị khóa → hệ thống chết hoàn toàn trong vài phút

**Plan B**:
- Deploy multi-region: Singapore + Tokyo
- Backup infra tối giản chạy ở GCP (multi-cloud, không chỉ AWS)
- DB snapshot sync mỗi 6 giờ
- Script auto failover: DNS switch sang GCP instance
- Deploy time: ≤ 24h (failover script đã test)

**Cost**:
- 1-2 tuần dev (~20–40 triệu VND)
- Tăng khoảng 20–30% chi phí hạ tầng hàng tháng

## Dependency 3: Vector DB / Embedding (RAG layer)

**Worst-case**: Vector DB fail → AI không tìm được context → trả lời sai hoặc vô nghĩa

**Plan B**:
- Fallback sang: local FAISS index (snapshot hàng ngày)
- Nếu cả RAG fail: fallback sang:
+ cached FAQ
+ rule-based answers
- Giảm dependency vào external vector DB
- Deploy time: ≤ 24h (đã có local index)

**Cost**:
- 1 tuần dev (~30–40 triệu VND)
- Thêm local storage

## Cascading Failure (ĐÃ FIX)
**Scenario**: OpenAI FAIL + AWS FAIL cùng lúc

**Chain hoạt động**:
1. Switch LLM → Claude (không phụ thuộc OpenAI)
2. Failover infra → GCP
3. Nếu RAG fail → dùng local FAISS
4. Nếu vẫn fail → serve cached FAQ + rule-based

**Kết quả**:
- System degrade (ít thông minh hơn) nhưng không chết

## Critical path
Chuẩn hóa dữ liệu tuyển sinh 
→ Legal/Compliance (đảm bảo thông tin chính xác)
→ Xây hệ thống trả lời + fallback (LLM + rule-based)
→ Tích hợp vào kênh chat của trường
→ Pilot với user thật

## Non-Critical tasks:
- UI/UX đẹp hơn
- Landing page
- Dashboard analytics nâng cao
- Marketing