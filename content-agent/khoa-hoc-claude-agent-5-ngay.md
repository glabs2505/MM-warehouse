# 📚 Mô Hình Dạy Học 5 Ngày: Claude AI Agent Tạo Content Tự Động
> **Học viên:** Adam | **Mục tiêu:** Freelance AI Automation cho Vietnamese Small Business  
> **Phong cách:** Harvard Case Method — Theory first, Application second  
> **Thời gian:** 2 giờ/ngày | **Tools:** Claude Code + Apify + PlenxAI

---

## 🎯 Tổng Quan Khoá Học

### Triết Lý Giảng Dạy (Harvard Case Method)
1. **Theory first, application second** — hiểu *tại sao* trước khi làm *như thế nào*
2. **Learn by doing** — mỗi ngày kết thúc bằng sản phẩm có thể nhìn thấy được
3. **Spaced repetition** — kiến thức ngày trước được dùng lại ở ngày sau
4. **Build toward a real deliverable** — cuối 5 ngày có sản phẩm pitch được cho khách hàng thật

### Mục Tiêu Cuối Khoá
- ✅ Hệ thống tạo content bilingual (English + Vietnamese) tự động
- ✅ Demo thật cho 1 salon Vietnamese ở Sydney
- ✅ Proposal sẵn sàng pitch khách hàng
- ✅ Dịch vụ có thể bán được ngay

### Tech Stack
| Tool | Vai trò | Chi phí |
|---|---|---|
| Claude Code v2.1.138 | AI Agent — não bộ hệ thống | Có sẵn |
| Apify | Scrape Google Reviews + competitor | Free tier |
| PlenxAI | Tạo ảnh AI cho content | Có sẵn |
| VS Code | Editor viết file .md | Miễn phí |

---

## 🗓️ NGÀY 1: KIẾN TRÚC & WORKFLOW ĐẦU TIÊN

### Mục Tiêu
> Cuối ngày có Agent chạy được lệnh đầu tiên trên máy

### Lý Thuyết Cốt Lõi

#### AI Agent vs Chatbot — Khác Nhau Thế Nào?
| Công cụ | Anh ra lệnh | Nó làm gì |
|---|---|---|
| ChatGPT web | "Viết bài quảng cáo" | Trả lời text trong cửa sổ chat |
| n8n | Kéo node + click Execute | Chạy workflow đã thiết kế sẵn |
| Claude Code | "Tạo 5 bài đăng cho salon X" | Tự đọc file, tự gọi API, tự tạo file mới trên máy |

> **Ví dụ kho hàng:** ChatGPT = nhân viên quầy lễ tân. n8n = băng chuyền tự động. Claude Code = nhân viên kho có chìa khoá master — anh nói "chuẩn bị lô hàng", nó tự đi làm hết.

#### Tại Sao Dùng File .md Làm "Bộ Não"?
- Database SQL → cần code
- Excel/Sheet → cần parse
- **Markdown (.md) → AI đọc trực tiếp** ✅

#### Kiến Trúc Thư Mục Chuẩn
```
content-agent/
├── CLAUDE.md                ← Bộ não chính — Agent đọc đầu tiên
├── context/                 ← WHO, WHAT, WHOM
│   ├── profile.md           ← Client là ai
│   ├── business.md          ← Dịch vụ gì
│   ├── audience.md          ← Khách hàng là ai
│   └── image/               ← Ảnh gốc của tiệm
├── reference/               ← Mẫu thiết kế tham khảo
│   └── good-posts/
├── .clot_skill/             ← SOP cho Agent
│   └── create-post.md
├── posts/                   ← Output bài đăng
│   └── images/              ← Ảnh được tạo
├── .env                     ← API keys (BẢO MẬT)
└── .gitignore
```

### Thực Hành Ngày 1

#### Bước 1: Kiểm tra Claude Code
```bash
claude --version
# Kết quả: 2.1.138 (Claude Code) ✅
```

#### Bước 2: Tạo thư mục dự án
```bash
cd C:\Users\kt946
mkdir content-agent
cd content-agent
```

#### Bước 3: Tạo sub-folders
```bash
mkdir context
mkdir context\image
mkdir reference
mkdir reference\good-posts
mkdir .clot_skill
mkdir posts
mkdir posts\images
```

#### Bước 4: Cài VS Code
```bash
winget install Microsoft.VisualStudioCode
```

#### Bước 5: Mở VS Code
```bash
code .
```

#### Bước 6: Viết CLAUDE.md
Nội dung mẫu cho salon massage:
```markdown
# Content Agent — [Tên Salon]

## About the Operator
- Name: Adam
- Role: Freelance AI automation specialist
- Location: Cabramatta, NSW 2166, Australia

## Client: [Tên Salon]
- Location: [Địa chỉ]
- Type: Vietnamese-owned massage & wellness centre
- Google Rating: [X]/5 ([N] reviews)
- Services: [Dịch vụ]
- USP: [Điểm mạnh]

## Tone & Style Rules
- English: friendly, professional, wellness-focused
- Vietnamese: warm, dùng "anh/chị/em" tự nhiên
- Always bilingual: English first, Vietnamese second
- Max 2-3 emoji per post

## Available Commands
- /create-post — Tạo 1 bài đăng mới
- /analyze-competitor — Phân tích đối thủ

## Critical Rules
- NEVER commit .env file
- NEVER post without operator approval
```

#### Bước 7: Tạo .env
```
APIFY_API_TOKEN=apify_api_xxxxxxxxxx
PLENXAI_API_KEY=pk_e0_xxxxxxxxxx
```

#### Bước 8: Test Agent lần đầu
```
Đọc file CLAUDE.md và tóm tắt:
1. Client của dự án này là ai?
2. Tone giọng English và Vietnamese khác nhau thế nào?
3. Có những commands nào?
```

#### Bước 9: Test tạo file
```
Tạo file context/profile.md cho [Tên Salon]
dựa trên thông tin trong CLAUDE.md.
Bổ sung: giờ mở cửa, thanh toán, điểm yếu hiện tại.
Format Markdown rõ ràng với headers.
```

### Sản Phẩm Ngày 1
- ✅ Thư mục `content-agent/` với đầy đủ sub-folders
- ✅ `CLAUDE.md` — bộ não Agent
- ✅ `.env` — API keys bảo mật
- ✅ `.gitignore` — bảo vệ keys
- ✅ Agent đọc file thành công
- ✅ Agent tạo `context/profile.md` tự động

### Bài Học Quan Trọng Ngày 1
> **Agent không chỉ trả lời — nó hành động trên máy tính của anh.**

---

## 🗓️ NGÀY 2: CODE — VIẾT SKILL + KẾT NỐI API

### Mục Tiêu
> Cuối ngày có SOP hoàn chỉnh + bài đăng bilingual thật + data từ reviews

### Thực Hành Ngày 2

#### Bước 1: Tạo Skill File
```
Tạo file .clot_skill/create-post.md
Đây là SOP hướng dẫn Agent tạo 1 bài đăng Facebook 
bilingual cho salon massage. File cần có:
- Mục tiêu của bài đăng
- Cấu trúc bài: Hook, Body, CTA
- Quy tắc tone giọng English + Vietnamese
- Format output chuẩn
- Ví dụ mẫu 1 bài hoàn chỉnh
```

**Kết quả:** Agent tạo 175 dòng SOP với 8 sections:

| Phần | Nội dung |
|---|---|
| Mục tiêu | 3 mục tiêu rõ ràng cho mỗi bài |
| Pre-flight | 4 câu hỏi xác định trước khi viết |
| Cấu trúc | Hook → Body → CTA |
| Tone rules | English vs Vietnamese tách biệt |
| Format output | Template chuẩn với frontmatter |
| Hashtag guide | Brand/geo/reach/topic tags, 5-8 tags |
| Ví dụ mẫu | 1 bài hoàn chỉnh song ngữ |
| Post-creation | Quy trình lưu + nhắc chờ duyệt |

#### Bước 2: Tạo Bài Đăng
```
Đọc file .clot_skill/create-post.md và tạo 1 bài đăng Facebook 
cho dịch vụ Remedial Massage của [Tên Salon].
Lưu kết quả vào posts/post-01-remedial-massage.md
```

**Format bài đăng chuẩn:**
```markdown
---
Post: 01 — Remedial Massage
Date: YYYY-MM-DD
Service: Remedial Massage
Goal: Awareness + Book lịch
Status: Draft — chờ duyệt
---

[ENGLISH VERSION]
Hook (pain point)...
Body (USP + benefits)...
CTA...

---
PHIÊN BẢN TIẾNG VIỆT
Hook (cảm xúc tự nhiên)...
Body (giải thích thân thiện)...
CTA...

---
Hashtags: #Brand #Geo #Service #Industry
🖼️ Gợi ý ảnh: [Mô tả ảnh phù hợp]
```

#### Bước 3: Kết Nối Apify — Scrape Reviews
```
Dùng APIFY_API_TOKEN từ file .env (không hiển thị token).
Gọi Apify actor "compass/google-maps-reviews-scraper"
để scrape reviews của "[Tên Salon], [Địa chỉ]".
Lưu kết quả vào context/competitor-analysis.md
```

#### Bước 4: Phân Tích Reviews
```
Đọc file context/competitor-analysis.md và cho tôi biết:
1. Khách hàng khen điều gì nhiều nhất?
2. Khách hàng phàn nàn điều gì?
3. Gợi ý 2 ý tưởng bài đăng dựa trên reviews thật này
```

#### Bước 5: Tạo Dashboard
```
Tạo file posts/dashboard.md tổng hợp tất cả bài draft:
- Tên file, Chủ đề, Hook đầu tiên, Status, Gợi ý ảnh
Trình bày dạng bảng dễ đọc
```

#### Bước 6: Kết Nối PlenxAI — Tạo Ảnh
**Endpoint chính xác:**
```
POST https://plenxai.com/api/v1/developer/generate/image
Header: X-API-Key: [key từ .env]
Body: {
  "prompt": "...",
  "model": "nano-banana-pro",
  "resolution": "1k",
  "aspect_ratio": "16:9"
}
```

**Lệnh Agent:**
```
Dùng PLENXAI_API_KEY từ file .env (không hiển thị key).
Gọi API POST https://plenxai.com/api/v1/developer/generate/image
Body JSON: {prompt, model, resolution, aspect_ratio}
Poll GET https://plenxai.com/api/v1/developer/status/{task_id}
Lưu ảnh vào posts/images/[tên].jpg
```

### Sản Phẩm Ngày 2
- ✅ `.clot_skill/create-post.md` — SOP 175 dòng
- ✅ 5+ bài đăng bilingual chất lượng cao
- ✅ `context/competitor-analysis.md` — data thật từ reviews
- ✅ `posts/dashboard.md` — tổng hợp content plan
- ✅ Ảnh AI đầu tiên được tạo thành công

### Bài Học Quan Trọng Ngày 2
> **Dùng data thật từ reviews để viết content — không phải đoán mò.**
> Agent phân tích điểm mạnh/yếu và tự đề xuất chiến lược content.

### ⚠️ Lưu Ý Bảo Mật
- **KHÔNG** để Agent hiển thị API keys ra màn hình
- Luôn dùng: *"Dùng KEY từ file .env (không hiển thị giá trị)"*
- Nếu lỡ lộ key → đổi key ngay trên dashboard

---

## 🗓️ NGÀY 3: DEMO — ĐÓNG GÓI & PITCH KHÁCH HÀNG

### Mục Tiêu
> Cuối ngày có sản phẩm hoàn chỉnh sẵn sàng pitch 1 salon thật

### Thực Hành Ngày 3

#### Bước 1: Tạo Ảnh Cho Tất Cả Bài
Dùng ảnh thật của tiệm làm reference:
```
Dùng PLENXAI_API_KEY từ .env.
Tạo ảnh cho post-01 với:
- references_urls: [URL ảnh thật của tiệm từ Google Maps]  
- prompt: [mô tả phù hợp với dịch vụ]
- model: nano-banana-pro
Lưu vào posts/images/post-01.jpg
```

> **Tại sao dùng reference ảnh thật?**
> Chủ tiệm nhận ra CHÍNH phòng của họ → không thể nói "lấy từ Google" → tăng trust ngay lập tức.

#### Bước 2: Tạo Proposal
```
Tạo file clients/[tên-salon]/proposal-[date].md
Proposal bilingual (English + Vietnamese) bao gồm:
- Tóm tắt vấn đề hiện tại của salon (dựa trên competitor-analysis.md)
- Giải pháp: hệ thống content tự động
- 3 gói dịch vụ với pricing
- Case study preview: 5 bài mẫu đã tạo
- CTA: book cuộc gặp
```

#### Bước 3: Pitch Script Tiếng Việt
```
Viết script cuộc gặp 10 phút bằng tiếng Việt cho Adam
để pitch dịch vụ content automation cho chủ tiệm massage.
Bao gồm: mở đầu, vấn đề, giải pháp, demo, close.
Tone: thân thiện, không bán hàng aggressive.
```

### Sản Phẩm Ngày 3
- ✅ 5 bài đăng + ảnh thật hoàn chỉnh
- ✅ Proposal bilingual
- ✅ Pitch script tiếng Việt
- ✅ Sẵn sàng gặp khách hàng

---

## 🗓️ NGÀY 4: MỞ RỘNG — THÊM SALON & TỰ ĐỘNG HOÁ

### Mục Tiêu
> Nhân bản hệ thống cho salon thứ 2, tối ưu quy trình

### Thực Hành Ngày 4
1. Copy template sang `/clients/salon-02/`
2. Update `CLAUDE.md` với thông tin salon mới
3. Scrape reviews salon mới bằng Apify
4. Tạo 5 bài đăng mới trong <30 phút
5. So sánh thời gian: salon 1 vs salon 2

### Bài Học Quan Trọng Ngày 4
> **Scalability** — quy trình đã được chuẩn hoá, thêm client mới chỉ mất 30 phút thay vì 2 tiếng.

---

## 🗓️ NGÀY 5: THƯƠNG MẠI HOÁ

### Mục Tiêu
> Đóng gói thành dịch vụ bán được, định giá, tìm client đầu tiên

### Framework Định Giá (3 Gói)

| Gói | Nội dung | Đối tượng |
|---|---|---|
| **Demo** (Miễn phí) | 5 bài + 5 ảnh | Đổi case study |
| **Basic** ($X/tháng) | 20 bài + ảnh/tháng | Salon nhỏ |
| **Premium** ($Y/tháng) | Content + Booking system | Salon muốn full automation |

### Go-To-Market
1. **Bước 1:** Build demo miễn phí cho 1 salon quen → xin case study
2. **Bước 2:** Post kết quả lên Vietnamese Facebook groups ở Sydney
3. **Bước 3:** Nhân rộng → 5 clients trong 6 tháng

### Thực Hành Ngày 5
```
Viết 1 bài đăng Facebook tiếng Việt cho cộng đồng
Vietnamese Sydney groups để chào dịch vụ content automation.
Dùng case study thật từ [tên salon] đã làm.
Hook: kết quả thật, không phải lời hứa.
```

---

## 🛠️ SHORTCUTS & CÔNG CỤ TIỆN ÍCH

### File start-agent.bat (Desktop shortcut)
```batch
@echo off
title Content Agent - AI Automation
color 0A
cd C:\Users\kt946\content-agent
claude
```
Double click → mở Agent ngay lập tức.

### Lệnh Agent Hay Dùng Nhất
```
# Tạo bài đăng
Đọc .clot_skill/create-post.md và tạo bài cho dịch vụ [X].
Lưu vào posts/post-NN-[topic].md

# Scrape reviews
Dùng APIFY_API_TOKEN từ .env (không hiển thị).
Scrape reviews "[Tên salon], [Địa chỉ]" → lưu context/reviews.md

# Tạo ảnh
Dùng PLENXAI_API_KEY từ .env (không hiển thị).
POST https://plenxai.com/api/v1/developer/generate/image
{prompt, model: nano-banana-pro, resolution: 1k}
Poll status → lưu posts/images/[tên].jpg

# Xem tất cả files
Liệt kê tất cả file .md trong dự án, nói mỗi file dùng để làm gì

# Dashboard
Đọc tất cả file trong posts/ và tạo dashboard.md tổng hợp
```

### ⚠️ Quy Tắc Bảo Mật Bắt Buộc
1. **KHÔNG** hiển thị API keys ra màn hình
2. **KHÔNG** commit file `.env` lên GitHub
3. Luôn dùng: *"từ file .env (không hiển thị giá trị)"*
4. Nếu lỡ lộ key → đổi key ngay lập tức

---

## 📊 KẾT QUẢ THỰC TẾ SAU 2 NGÀY HỌC

| Ngày | Thời gian | Sản phẩm |
|---|---|---|
| Ngày 1 | 2 tiếng | Setup hoàn chỉnh + Agent chạy |
| Ngày 2 | 2 tiếng | 5 bài bilingual + Reviews data + Ảnh AI |
| **Tổng** | **4 tiếng** | **Content package đủ để pitch khách hàng** |

### Bài Đăng Đã Tạo Cho Sunrise Relax Massage
| # | Chủ đề | Goal | Hook |
|---|---|---|---|
| 01 | Remedial Massage | Awareness + Book lịch | "That ache isn't going away on its own" |
| 02 | Relaxation Massage | Khách mới | Hook cảm xúc cá nhân |
| 03 | Health Fund Policy | Trust + Minh bạch | Chủ động, không phòng thủ |
| 05 | Social Proof | Trust + Lần đầu thử | Quote thật từ Robbie Lloyd |
| 06 | Google Review | Tăng reviews | "Anh chị có hài lòng không?" |

---

## 💡 INSIGHT QUAN TRỌNG

### Tại Sao Hệ Thống Này Hoạt Động?
1. **Data thật** — dùng reviews thật để viết content, không đoán mò
2. **Bilingual thông minh** — English cho khách Úc, Vietnamese cho cộng đồng
3. **Chiến lược, không chỉ content** — Agent giải thích *tại sao* chọn góc tiếp cận đó
4. **Scalable** — thêm client mới chỉ cần update CLAUDE.md

### Điều Làm Hệ Thống Khác Biệt
> Một agency content thông thường viết bài chung chung.  
> Hệ thống này dùng **data thật từ reviews** để tạo content giải quyết đúng vấn đề của salon — ví dụ: review 1 sao về health fund → tạo bài minh bạch chính sách → xử lý khủng hoảng bằng content.

### Về Ảnh AI
- **Không dùng** ảnh AI thuần tuý — trông không thật, chủ tiệm mất tin
- **Nên dùng** ảnh thật của tiệm làm `references_urls` trong PlenxAI
- Kết quả: ảnh vừa đẹp hơn gốc, vừa là không gian thật của họ

---

## 🗺️ LỘ TRÌNH PHÁT TRIỂN

```
Hiện tại (Freelancer)
    ↓ 6 tháng
5 clients Vietnamese salon ở Sydney
    ↓ Năm 1-2
Agency nhỏ — thuê thêm người, scale
    ↓ Năm 3+
Khoá học/cộng đồng cho Vietnamese small business owners
```

---

*Tài liệu này được tạo từ buổi học thực tế ngày 16/05/2026*  
*Học viên: Adam | Giảng viên: Claude AI | Phương pháp: Harvard Case Method*