# YouTube Automation Example: Sunrise Relax Massage

## Project Overview
Automated YouTube Shorts pipeline for Sunrise Relax Massage, focusing on bilingual wellness tips.

## Components
1. **Google Sheets:** Idea database and status tracker.
2. **n8n Workflow:** Orchestration engine (`workflows/youtube-shorts-pipeline.json`).
3. **Gemini AI:** Script and Image Prompt generation (`prompts/gemini-script.md`).
4. **OpenAI (DALL-E 3):** Background image generation (Alternative to PlenxAI).
5. **Telegram:** Approval step and file delivery.

## Setup Instructions
1. Import `workflows/youtube-shorts-pipeline.json` into your n8n instance.
2. Set up the Google Sheet using the `google-sheets-schema.csv` format.
3. Configure your API keys (Google Sheets, Gemini, OpenAI, Telegram) in n8n credentials.
4. **Final Step:** Use the generated image and script in **CapCut** (installed on your machine) to create the final Short.

## Why OpenAI?
Since PlenxAI tokens are out, we use DALL-E 3 to generate a high-quality, professional image for your video background. You can then overlay the bilingual text in CapCut.