# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## User Profile
- **Name:** Adam (anh Adam) — glabs2505@gmail.com
- **Location:** Cabramatta, NSW 2166, Sydney, Australia
- **Work:** AI automation freelancer (after 6PM)
- **Language preference:** Giải thích bằng tiếng Việt, code bằng tiếng Anh

## Machine
- **OS:** Windows 11 Pro, user account: `kt946`
- **Hardware:** i9-12900KS, 32GB RAM
- **Key tools installed:** Node.js v24.15.0, Python 3.11.9, Git 2.54.0, VS Code 1.120.0

## Project Structure

| Directory | Purpose |
|-----------|---------|
| `content-agent/` | Social media content for Sunrise Relax Massage (client) |
| `portfolio-website/` | Adam's personal portfolio (HTML/CSS/JS) |
| `youtube-automation-example/` | YouTube Shorts pipeline template for Sunrise Relax Massage |
| `.n8n/` | n8n data: workflows, credentials DB (SQLite), logs |
| `cake/cake/` | Rust distributed LLM inference across GPU cluster (CUDA/Metal/Vulkan) |
| `github.repos/n8n-skills/` | Claude Code skills plugin for building n8n workflows via n8n-mcp |

Each sub-project has its own `CLAUDE.md` — always read it before working in that directory:
- `content-agent/CLAUDE.md` — tone/style rules, bilingual post conventions for Sunrise Relax Massage
- `portfolio-website/CLAUDE.md` — design system, CSS variables, JS patterns, deploy checklist
- `youtube-automation-example/CLAUDE.md` — pipeline flow, Google Sheet schema, Gemini prompt format
- `cake/cake/CLAUDE.md` — build commands per GPU backend, cluster topology, test/bench rules
- `github.repos/n8n-skills/CLAUDE.md` — skill structure, MCP tool reference, evaluation conventions

### portfolio-website
Static site — **no build step, no framework**. Open `index.html` directly in a browser or via VS Code Live Server. The contact form handler at `script.js:142` is a mock `setTimeout` and needs a real endpoint to send messages.

### content-agent
Slash commands available in this sub-project: `/create-post` (bilingual Facebook post SOP) and `/analyze-competitor`. Posts are saved as `posts/post-NN-topic.md`.

### root `package.json`
Has `openai: ^6.36.0` installed for any ad-hoc Node scripts that call the OpenAI API directly at the workspace root.

## n8n

```powershell
# Start n8n (http://localhost:5678)
npx n8n

# Check version
npx n8n --version   # v2.20.8

# Data directory
C:\Users\kt946\.n8n\
```

**Import a workflow:** In n8n UI → Workflows → Import from File → select `.json` from `workflows/` or `~/Downloads/`.

**Export a workflow:** In n8n UI → open workflow → ⋮ menu → Download → saves as `.json`.

**Credentials:** Encrypted in `.n8n/database.sqlite` (key in `.n8n/config`). Do not copy `config` or `database.sqlite` to untrusted machines.

**Custom node:** `@fal-ai/n8n-nodes-fal v1.0.1` is installed in `.n8n/nodes/` (FAL AI integration).

**ngrok tunnel** provides the public HTTPS webhook URL. Current URL is set in `.n8n\.env` as `N8N_WEBHOOK_URL`. If ngrok restarts and changes the URL, update `.n8n\.env` and reconfigure any webhook nodes in affected workflows.

## Tech Stack & Services
- **AI:** Google Gemini (scripts, analysis), OpenAI DALL-E 3 (image generation)
- **Automation:** n8n v2.20.8 (self-hosted, Windows)
- **Storage:** Google Sheets, Google Calendar
- **Notifications/Delivery:** Telegram bot @RungxanhBot
- **Video:** PlenxAI (veo-3-fast model), CapCut (manual edit/export)
- **Tunnel:** ngrok (HTTPS webhook into local n8n)
- **Preference:** free or low-cost tools

## Active Automations
1. **BĐS Cabramatta → Telegram:** Schedule (3 days) → scrape allhomes.com.au → Gemini analysis → PlenxAI video → Google Sheets → Telegram sendVideo
2. **YouTube Shorts pipeline:** Google Sheets idea tracker → n8n → Gemini script → DALL-E 3 image → Telegram approval → CapCut assembly
3. **Content agent:** Bilingual (EN/VI) social posts for Sunrise Relax Massage

## API Keys
- `~/.env` and `~/api-keys-master.env` — root-level keys (OpenAI, Telegram, ngrok, Buffer)
- `content-agent/.env` — Apify and PlenxAI keys
- Never commit any `.env` file

## Telegram Bot
- Bot: @RungxanhBot
- Used for delivery (send video/message) and approval steps in n8n workflows

## Quick Launchers
- `Desktop/start-agent.bat` — opens Claude Code in `content-agent/` with title "Content Agent - Sunrise Relax Massage"
