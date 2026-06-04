# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project
Tạo content mạng xã hội bilingual (EN/VI) cho **Sunrise Relax Massage** (Warwick Farm, NSW 2170).
Operator: Adam — VietTech Automation.

## Client
- **Google Rating:** 4.3/5
- **Services:** Remedial massage, relaxation massage, cupping
- **USP:** Bilingual (Vietnamese + English), professional therapists

## Target Audience
- Primary: English-speaking locals — Warwick Farm / Liverpool area
- Secondary: Cộng đồng người Việt ở Western Sydney

## Tone & Style Rules
- English: friendly, professional, wellness-focused
- Vietnamese: ấm áp, cộng đồng, dùng "anh/chị/em" tự nhiên
- Luôn bilingual: English trước, Vietnamese sau
- Tối đa 2–3 emoji mỗi bài
- Không dùng false urgency hoặc clickbait

## File Conventions
- Post files: `posts/post-NN-topic.md`
- Images: PNG hoặc JPG

## Available Commands
- `/create-post` — Tạo 1 bài đăng mới cho salon
- `/analyze-competitor` — Phân tích fanpage đối thủ

## Tools
| Tool | Purpose |
|------|---------|
| Apify | Scrape competitor content |
| PlenxAI | Image generation |
| n8n v2.20.8 | Automation (scheduling, posting pipeline) — `npx n8n`, port 5678 |

## Critical Rules
- NEVER commit `.env` file
- NEVER post without operator approval
- ALWAYS ask before deleting files
