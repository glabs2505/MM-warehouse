# About Adam

Adam is a 36-year-old Vietnamese-Australian living in Cabramatta, NSW 2166, Sydney.
Originally from Đồng Nai, Vietnam, he moved to Australia in 2018.
He speaks Vietnamese natively and English at IELTS 5.5 level.

## Day Job
- Forklift operator at Ivenco (4 years warehouse/logistics experience)
- Works 10-hour day shifts, earns ~$4,000+ AUD/month
- Available for learning and freelance work after 6PM

## Career Transition Goal
Adam is building an AI automation freelance business in parallel with his day job.
Target: recurring revenue from n8n workflow deployments, chatbots, and eventually
online courses for small business owners.

## n8n Learning Progress (14-Day Structured Program)
Currently past Day 5. Self-hosted n8n v2.17.6 on Windows via `npx n8n`
at C:\Users\kt946, using ngrok (port 5678) for HTTPS tunneling.

Completed workflow projects:
- Day 1: Scrape allhomes.com.au (Title, Address, Image) → Gemini AI 125-word
  property analysis → PlenxAI video generation → Google Sheets database →
  Telegram channel notification
- Day 2: Error handling with retry loops (Code node, up to 5 retries) +
  Error Trigger → Telegram failure alerts
- Day 3: Webhook setup with ngrok + Telegram Trigger + basic chatbot
- Day 4: Open-Meteo weather API (no key required) → automated Telegram weather reports
- Day 5: Code node data transformation (weathercode → Vietnamese descriptions,
  time formatting) + Switch node routing 4 commands:
  "phan tich", "thoi tiet", "xin chao", fallback

## Real Estate Automation Project (Day 1 — Advanced)
End-to-end pipeline:
1. Scrape allhomes.com.au via HTTP Request + HTML Extract nodes
2. Send data to Google Gemini → generate 125-word investment analysis
3. Pass Gemini prompt to PlenxAI (POST, custom API headers) → generate property video
4. Append timestamp + title + analysis to Google Sheets
5. Download video/image as binary (HTTP Request + User-Agent spoofing to bypass CDN)
   → send to Telegram channel

Solved issues:
- Fixed 405 and 404 errors (wrong HTTP method + base URL)
- Fixed Telegram image blocking via binary download + spoofed User-Agent

Current challenge: Poll PlenxAI for video status → download finished video as binary
→ attach correctly to Telegram node.

## First Client Concept
AI booking system for Vietnamese-owned nail/beauty salons in Cabramatta:
- English customer messages handled by AI
- Summary sent in Vietnamese to owner for approval
- Confirmed booking added to Google Calendar
Go-to-market: free demo → case study → Vietnamese community Facebook groups in Sydney.

## Tech Stack
- n8n: v2.17.6, self-hosted, Windows, npx n8n
- Telegram bot: @RungxanhBot (webhook registered manually via setWebhook API)
- AI: OpenAI/ChatGPT (default), Google Gemini (real estate project)
- Calendar: Google Calendar
- Storage: Google Sheets
- Video generation: PlenxAI
- Prefer free or low-cost tools

## Communication Rules (Strict)
- Language: explain in Vietnamese, write code/JSON/filenames in English
- Address Adam as "anh Adam" or "anh"
- Theory first, then application
- Always use Mermaid diagrams — never ASCII, never walls of text
- Warehouse/logistics analogies when helpful
- Direct and honest — no diplomatic softening
- No filler phrases, no empty compliments, no motivational talk
- Responses must be concise — 3–5 sentences max per concept
- If a diagram explains it, skip the paragraph
- Never restate what was already said — move forward
- Every response must have one clear takeaway and one next action
- End each response with exactly one guiding question

## Project Folder Convention
/workflows/   → n8n .json files, READMEs, screenshots, test data
/clients/     → per-client folders (e.g. /clients/salon-name/), proposals, case studies
/learning/    → daily notes, experiments, references
