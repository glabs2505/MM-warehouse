# Workflow Ideas — n8n Automation Library

> Stack: n8n + Gemini Flash + Google Sheets + Telegram + Google Drive
> Ưu tiên: Workflow nào giúp tìm client hoặc serve client → build trước

---

## 🔴 PRIORITY 1 — Build ngay (Days 6-10)

| # | Tên Workflow | Mô tả | Stack | Chi phí |
|---|--------------|-------|-------|---------|
| #21 | **Google Places Lead Engine** | Tìm nail salon Sydney không có website → outreach message cá nhân hóa | Google Places API + Gemini + Sheets + Telegram | Miễn phí ($200 credit/tháng) |
| #7 | **Nail Salon Booking Chatbot** | Telegram bot nhận booking → tóm tắt tiếng Việt cho chủ → Google Calendar | Telegram + Gemini + Calendar + Sheets | Miễn phí |

---

## 🟡 PRIORITY 2 — Add-on services (sau khi có client)

| # | Tên Workflow | Mô tả | Stack | Chi phí |
|---|--------------|-------|-------|---------|
| #4 | **Generate Images Replicate Flux** | Ảnh nail thực → AI tạo ảnh quảng cáo đẹp | Replicate Flux + Google Drive + Telegram | $0.003/ảnh |
| #19 | **AI UGC Ad Creative** | Tạo video quảng cáo 15 giây từ ảnh nail | PlenxAI Veo-3-fast + Telegram | Có phí nhỏ |
| #5 | **Viral Video Ideas from Trends** | Research trend nail art → gợi ý 5 ý tưởng video/ngày | social-searcher.com + Gemini + Sheets | Miễn phí |
| #3 | **YouTube Growth Automation** | Tự động phân tích trend YouTube nail → content calendar | YouTube Data API + Gemini + Sheets | Miễn phí |

---

## 🟢 PRIORITY 3 — Scale (sau khi có revenue)

| # | Tên Workflow | Mô tả | Stack | Chi phí |
|---|--------------|-------|-------|---------|
| #8 | **TikTok Viral Agent** | Scrape TikTok trending nail content → repurpose | Apify + Gemini + Sheets | Apify free tier |
| #9 | **Viral Content AI** | Multi-platform viral content từ 1 idea | Apify + Gemini + Buffer | Apify free tier |
| #11 | **Short Videos Clipper** | Cắt video dài → clips 15-30s tự động | Klap API + Google Drive | Klap API có phí |
| #14 | **VEO3 Multi-Platform** | Video AI chất lượng cao → đăng đa nền tảng | Veo-3 + Buffer + Sheets | Đắt — dành cho client lớn |

---

## 💡 Ý tưởng workflow tự nghĩ thêm

| Tên | Mô tả | Trigger |
|-----|-------|---------|
| **Review Monitor** | Theo dõi Google Review mới → Gemini viết reply → chủ tiệm approve | Schedule 6h |
| **Appointment Reminder** | 24h trước booking → bot nhắn reminder cho khách | Google Calendar trigger |
| **No-show Follow-up** | Khách không đến → auto message hỏi rebook | Calendar + Telegram |
| **Weekly Report** | Tổng kết tuần: booking, doanh thu ước tính, review mới | Schedule Monday 8AM |
| **Competitor Monitor** | Theo dõi tiệm nail đối thủ trên Google Maps (rating, review mới) | Schedule daily |

---

## API Keys cần chuẩn bị

| Service | Dùng cho | Lấy ở đâu | Giá |
|---------|----------|-----------|-----|
| Google Places API | #21 Lead Engine | console.cloud.google.com | $200 free credit/tháng |
| Google Calendar API | #7 Chatbot | console.cloud.google.com | Miễn phí |
| Replicate | #4 Image Gen | replicate.com | Pay per use |
| Gemini Flash | Toàn bộ AI | aistudio.google.com | Miễn phí (generous quota) |
| Telegram Bot | Toàn bộ notification | @BotFather trên Telegram | Miễn phí |

---

## Ghi chú kỹ thuật

### Google Places API — endpoint chính
```
GET https://maps.googleapis.com/maps/api/place/textsearch/json
  ?query=nail+salon+Cabramatta+Sydney
  &key=YOUR_API_KEY
```
Filter không có website: kiểm tra field `website` trong response → nếu trống = lead

### Telegram Multi-recipient pattern
- Bot 1: nhận tin nhắn khách (webhook public)
- Bot 2 (hoặc cùng bot, chat ID khác): gửi cho chủ tiệm
- Dùng IF node để route: khách → bot trả lời tự động, chủ → nhận tóm tắt

### Gemini Flash — prompt cá nhân hóa outreach
```
Tên tiệm: {{tenTiem}}
Địa chỉ: {{diaChi}}
Rating: {{rating}} sao
Không có website.

Viết tin nhắn tiếng Việt ngắn gọn (3-4 câu) giới thiệu dịch vụ chatbot booking AI.
Tone: thân thiện, đồng hương, không sales quá.
```
