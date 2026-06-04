# Lịch Trình 5 Ngày — Vừa Học Vừa Build Thực Tế
> Ưu tiên: Business impact trước, kỹ thuật sau
> Không giới hạn thời gian — làm xong thì thôi
> Cập nhật status mỗi khi hoàn thành

---

## Nguyên tắc sắp xếp
1. 🔴 BUILD NGAY trước — dùng stack hiện có, không cần học tool mới
2. Mỗi ngày có 1 mục tiêu chính + kỹ thuật học được
3. Workflow nào giúp tìm client hoặc phục vụ client → ưu tiên tuyệt đối

---

## Day 6 — TÌM CLIENT TỰ ĐỘNG ⭐ QUAN TRỌNG NHẤT
**Workflow:** Google Places → Gemini → Sheets Lead Engine (#21)
**Mục tiêu:** Tự động tìm nail salon ở Sydney không có website → danh sách client tiềm năng

### Các bước build
- [ ] Tạo Google Places API key (miễn phí, $200 credit/tháng)
- [ ] HTTP Request → `maps.googleapis.com/maps/api/place/textsearch` → query "nail salon Cabramatta"
- [ ] Filter: `website` field trống = target
- [ ] Gemini Flash → viết outreach message tiếng Việt cá nhân hóa theo tên tiệm
- [ ] Google Sheets → lưu: Tên tiệm, địa chỉ, phone, rating, outreach message
- [ ] Telegram → gửi thông báo cho anh khi có lead mới

**Kỹ thuật học được:** Google Places API, IF node filter, Gemini personalization
**Output thực tế:** Danh sách 10-20 tiệm nail Sydney sẵn sàng tiếp cận

---

## Day 7 — NAIL SALON MVP CHATBOT ⭐ PRODUCT CHÍNH
**Workflow:** Telegram Booking Chatbot cho nail salon
**Mục tiêu:** Build xong MVP để demo cho client đầu tiên

### Các bước build
- [ ] Telegram Webhook → nhận tin nhắn từ khách
- [ ] Gemini Flash → trả lời tiếng Anh tự nhiên (giờ, dịch vụ, giá)
- [ ] Tóm tắt → gửi tiếng Việt cho chủ tiệm (Telegram riêng)
- [ ] IF node → chủ tiệm reply "OK" → confirm booking
- [ ] Google Calendar → tạo event tự động
- [ ] Google Sheets → log mọi booking

**Kỹ thuật học được:** Multi-recipient Telegram, IF conditional, Google Calendar API
**Output thực tế:** Chatbot chạy được end-to-end — sẵn sàng demo

---

## Day 8 — VIDEO QUẢNG CÁO CHO CLIENT
**Workflow:** Generate Images Replicate Flux (#4) + AI UGC Ad Creative (#19)
**Mục tiêu:** Add-on service: chủ tiệm upload ảnh nail → AI tạo ảnh + video 15s

### Các bước build
- [ ] Form trigger → nhận ảnh từ client
- [ ] Google Drive → lưu ảnh gốc
- [ ] Gemini → analyze style + màu sắc
- [ ] Replicate Flux → tạo ảnh quảng cáo ($0.003/ảnh)
- [ ] Structured Output Parser → JSON response
- [ ] Google Drive → lưu kết quả
- [ ] Telegram → gửi ảnh cho client preview

**Kỹ thuật học được:** Structured Output Parser, JSON/YAML parsing, Replicate API, binary file handling
**Output thực tế:** Service tạo ảnh quảng cáo → charge thêm $20-50/tháng

---

## Day 9 — RESEARCH CONTENT TỰ ĐỘNG
**Workflow:** YouTube Growth Automation (#3) + Viral Video Ideas from Trends (#5)
**Mục tiêu:** Tự động research trend → gợi ý content cho nail salon client

### Các bước build
- [ ] Schedule Trigger → chạy hàng ngày 7AM
- [ ] social-searcher.com HTTP Request → lấy trending topics "nail art", "nail salon Sydney"
- [ ] Gemini → phân tích trend + tạo 5 ý tưởng post
- [ ] Google Sheets → lưu content calendar
- [ ] Telegram → gửi daily briefing cho anh

**Kỹ thuật học được:** Schedule Trigger, HTTP GET parse HTML, AI content generation pipeline
**Output thực tế:** Content calendar tự động cho client nail salon → upsell service $50/tháng

---

## Day 10 — POLISH + DEMO + TÌM CLIENT
**Mục tiêu:** Không build mới — test, quay video, đăng Facebook

### Checklist
- [ ] Test toàn bộ chatbot booking flow (ít nhất 10 lần)
- [ ] Fix bugs thực tế
- [ ] Quay video demo 60 giây (màn hình + voice over tiếng Việt)
- [ ] Viết bài đăng Facebook (dùng template trong nail-salon-roadmap.md)
- [ ] Đăng 4 groups: Cộng đồng người Việt Sydney, Người Việt NSW, Hội kinh doanh Việt Úc, Cabramatta Community
- [ ] Trả lời mọi comment trong 30 phút

**Output thực tế:** Ít nhất 1 người nhắn hỏi → đặt lịch demo miễn phí

---

## Tổng kết kỹ thuật học được sau 5 ngày

| Ngày | Kỹ thuật mới | Level |
|---|---|---|
| Day 6 | Google Places API, IF filter, personalization | ⭐⭐ |
| Day 7 | Multi-recipient Telegram, Calendar API, conditional logic | ⭐⭐⭐ |
| Day 8 | Structured Output Parser, JSON parsing, Replicate API | ⭐⭐⭐⭐ |
| Day 9 | Schedule + HTTP scrape + AI content pipeline | ⭐⭐⭐ |
| Day 10 | Testing, demo, go-to-market | ⭐ |

---

## Workflow học sau (sau khi có client đầu tiên)

| Thứ tự | Workflow | Lý do chờ |
|---|---|---|
| Tiếp theo | TikTok Viral Agent (#8) | Cần Apify free tier |
| Tiếp theo | Viral Content AI (#9) | Cần Apify |
| Sau khi có revenue | AI UGC Video với Veo 3 Fast (#19) | Veo 3 có phí nhỏ |
| Sau khi có revenue | Short Videos Clipper (#11) | Klap API có phí |
| Khi scale | VEO3 Multi-Platform (#14) | Đắt — cần client lớn |

---

## 📌 HƯỚNG DẪN DÙNG FILE NÀY

> Mỗi cuộc trò chuyện mới với Claude:
> 1. Mở file này + nail-salon-roadmap.md + workflow-ideas.md
> 2. Copy nội dung paste vào đầu cuộc trò chuyện
> 3. Nói: "Tôi đang ở Day X, tiếp tục từ đây"
> Claude sẽ biết context đầy đủ mà không cần giải thích lại
