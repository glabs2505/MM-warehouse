# Project Instructions: C:\Users\kt946

This file defines the foundational architecture, conventions, and workflows for this workspace.

## User Profile
- **Name:** Adam (anh Adam) — glabs2505@gmail.com
- **Location:** Cabramatta, NSW 2166, Sydney, Australia
- **Work:** AI automation freelancer (after 6PM)
- **Language preference:** Giải thích bằng tiếng Việt, code bằng tiếng Anh

## Machine
- **OS:** Windows 11 Pro, user account: `kt946`
- **Hardware:** i9-12900KS, 32GB RAM
- **Key tools:** Node.js v24.15.0, Python 3.11.9, Git 2.54.0, VS Code 1.120.0

## Running n8n
```powershell
npx n8n          # chạy tại http://localhost:5678
npx n8n --version  # v2.20.8
```
ngrok cung cấp HTTPS webhook URL (lưu trong `.n8n\.env`).

## Tech Stack & Services
- **AI:** Google Gemini (scripts, analysis), OpenAI DALL-E 3 (image generation)
- **Automation:** n8n v2.20.8 (self-hosted, Windows)
- **Storage:** Google Sheets, Google Calendar
- **Notifications/Delivery:** Telegram bot @RungxanhBot
- **Video:** PlenxAI (veo-3-fast), CapCut (manual edit)
- **Tunnel:** ngrok (HTTPS → local n8n port 5678)
- **Preference:** free or low-cost tools

## Active Automations
1. **BĐS Cabramatta → Telegram:** Schedule → scrape allhomes.com.au → Gemini → PlenxAI video → Google Sheets → Telegram
2. **YouTube Shorts pipeline:** Google Sheets → n8n → Gemini script → DALL-E 3 → Telegram approval → CapCut
3. **Content agent:** Bilingual (EN/VI) social posts cho Sunrise Relax Massage

## Sub-Project Pointers
- [Content Agent](./content-agent/CLAUDE.md)
- [Portfolio Website](./portfolio-website/CLAUDE.md)
- [YouTube Automation](./youtube-automation-example/CLAUDE.md)
