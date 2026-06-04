# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project
YouTube Shorts automation pipeline for **Sunrise Relax Massage** (Warwick Farm, NSW).
Pipeline tạo video ngắn bilingual (EN/VI) về wellness, đăng YouTube Shorts.

## Pipeline Flow
```
Google Sheets (idea tracker)
  → n8n workflow
    → Gemini AI (generate script + video prompt)
    → DALL-E 3 (generate background image)
    → Telegram (approval step + file delivery)
      → CapCut (manual: overlay text, export as Short)
```

## Key Files
| File | Purpose |
|------|---------|
| `workflows/youtube-shorts-pipeline.json` | Import vào n8n |
| `prompts/gemini-script.md` | Prompt template cho Gemini, output JSON |
| `google-sheets-schema.csv` | Schema cho Google Sheet idea tracker |

## Google Sheet Columns
`id` · `topic` · `target_audience` · `english_script` · `vietnamese_script` · `video_prompt` · `status` · `youtube_url`

Status values: `pending` → `approved` → `published`

## Gemini Prompt Output (JSON)
```json
{
  "english_script": "...",
  "vietnamese_script": "...",
  "video_visual_prompt": "..."
}
```
Prompt nhận `{{ $json.topic }}` và `{{ $json.target_audience }}` từ n8n expression.

## Setup
1. Import `workflows/youtube-shorts-pipeline.json` vào n8n v2.20.8
2. Tạo Google Sheet theo schema `google-sheets-schema.csv`
3. Cấu hình credentials trong n8n: Google Sheets, Gemini, OpenAI, Telegram
4. CapCut (đã cài sẵn trên máy) — dùng để ghép text + export Short cuối cùng

## n8n
- Version: v2.20.8 (self-hosted, `npx n8n`, port 5678)
- Webhook HTTPS qua ngrok
