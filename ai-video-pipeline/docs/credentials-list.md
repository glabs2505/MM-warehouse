# Danh sách Credentials — v2 (đã fix)

## Environment Variables → thêm vào `C:\Users\kt946\.n8n\.env`

| Tên biến | Mô tả | Cách lấy |
|----------|-------|----------|
| `OPENAI_API_KEY` | OpenAI key | platform.openai.com/api-keys |
| `FAL_API_KEY` | Fal.ai key | fal.ai → Dashboard → Keys |
| `FB_PAGE_ID` | ID Facebook Page | facebook.com/page → About |
| `FB_PAGE_ACCESS_TOKEN` | Facebook Page token | Graph API Explorer |
| `TELEGRAM_ADMIN_CHAT_ID` | Chat ID của bạn | /getUpdates API |
| `TELEGRAM_BOT_TOKEN` | Bot token của RungxanhBot | @BotFather → /mybots |

> ⚠️ `TELEGRAM_BOT_TOKEN` bắt buộc có — Code node dùng nó để gửi cảnh báo timeout trực tiếp cho user, không qua n8n node.

## n8n Credentials — cài trong n8n UI

| Tên | Loại | Node sử dụng |
|-----|------|-------------|
| `RungxanhBot` | Telegram API | Tất cả Telegram nodes |
| `Google Drive OAuth` | Google Drive OAuth2 | Upload to Google Drive, Make File Public |
| `Google Sheets OAuth` | Google Sheets OAuth2 | Google Sheets: Log |

> Google Drive và Google Sheets có thể dùng chung 1 OAuth project — xem setup-vi.md.

## Google Sheets — tên cột (hàng 1, tab `VideoLog`)

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| Timestamp | Script 60s | Video URL | Facebook ID | Audio File ID | Status |

## Thay đổi so với v1

| v1 | v2 |
|----|----|
| tmpfiles.org (không ổn định) | Google Drive (ổn định, không hết hạn) |
| TikTok node (cần 2–4 tuần duyệt) | Bỏ TikTok — thêm sau khi có approval |
| Timeout âm thầm fail | Timeout gửi Telegram cảnh báo + request_id |
| `TIKTOK_ACCESS_TOKEN` | Không cần nữa |
| `TELEGRAM_BOT_TOKEN` (chưa có) | Bắt buộc có trong v2 |
