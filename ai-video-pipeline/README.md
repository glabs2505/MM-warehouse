# AI Character Video Pipeline — Infinitalk

Automated pipeline: Vietnamese script → AI avatar lip-sync video → Facebook + TikTok.

## Quick Start
1. Add API keys to `C:\Users\kt946\.n8n\.env`
2. Import `workflows/ai-character-video-pipeline.json` into n8n
3. Update credentials (Telegram, Google Sheets) inside n8n UI
4. Replace avatar image URL in node "🔧 Extract Input"
5. Create Google Sheet with tab named `VideoLog` + 6 column headers
6. Activate workflow → send Vietnamese text to @RungxanhBot

## Full setup: `docs/setup-vi.md` (Vietnamese)
## Credentials list: `docs/credentials-list.md`
## Test payload: `test/test-payload.json`

## Flow
```
Telegram → GPT-4o-mini → OpenAI TTS (nova) → tmpfiles.org
→ Fal.ai Infinitalk (poll ~30s×20) → Facebook Graph API
→ TikTok Content API → Google Sheets → Telegram ✅
```

## Estimated cost per video: $0.06–$0.17 USD
