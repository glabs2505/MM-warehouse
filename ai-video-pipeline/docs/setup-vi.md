# Hướng dẫn cài đặt AI Character Video Pipeline — v2

**Phiên bản:** 2.0.0 | **Cập nhật:** 30/05/2026  
**Fix:** tmpfiles → Google Drive | Bỏ TikTok | Timeout notification

---

## Tổng quan quy trình v2

```
Telegram (script)
  → GPT-4o-mini (viết lại 60 giây)
  → OpenAI TTS (giọng nova)
  → Google Drive (lưu audio, public link)
  → Fal.ai Infinitalk (render avatar video, poll tối đa 10 phút)
  → Facebook Page (đăng video qua URL)
  → Google Sheets (log)
  → Telegram ✅
```

**Chi phí mỗi video:** ~$0.06–$0.17 USD

---

## BƯỚC 1: Lấy API Keys

### 1.1 OpenAI API Key
1. Vào https://platform.openai.com/api-keys → **Create new secret key**
2. Tên: `n8n-video-pipeline` → Copy key (`sk-...`)
3. Cần ít nhất $5 credit trong tài khoản

### 1.2 Fal.ai API Key
1. Đăng ký https://fal.ai → Dashboard → **API Keys** → **Add key**
2. Tên: `n8n-infinitalk` → Copy key
3. Billing → nạp tối thiểu $5

### 1.3 Telegram Bot Token
Bạn đã có @RungxanhBot. Lấy token:
1. Vào Telegram → tìm **@BotFather**
2. Gõ `/mybots` → chọn @RungxanhBot → **API Token**
3. Copy token (format: `1234567890:ABCDEFxxxxxxxxxxxxx`)

### 1.4 Telegram Chat ID của bạn
1. Gửi tin nhắn bất kỳ cho @RungxanhBot
2. Mở URL này (thay `{TOKEN}` bằng bot token vừa lấy):
   ```
   https://api.telegram.org/bot{TOKEN}/getUpdates
   ```
3. Tìm `"chat":{"id":XXXXXXXXX}` → đó là Chat ID của bạn

### 1.5 Facebook Page Access Token

**Tạo Facebook Developer App:**
1. Vào https://developers.facebook.com → **My Apps** → **Create App**
2. Chọn **Business** → Next → Tên: `AI Video Publisher` → Create

**Lấy Page Access Token:**
1. Trong app → sidebar → **Tools** → **Graph API Explorer**
2. Dropdown **Meta App** → chọn app vừa tạo
3. Dropdown **User or Page** → **Get Page Access Token** → chọn Page → Authorize
4. Copy token từ ô input

**Lấy Page ID:**
1. Vào Facebook Page → **About** → cuộn xuống → copy **Page ID**

---

## BƯỚC 2: Chuẩn bị Avatar Image

1. Chọn ảnh avatar (khuôn mặt rõ, nhìn thẳng, nền đơn giản, ≥512×512)
2. Upload lên https://imgbb.com → sau khi upload → click ảnh → copy **Direct link**
   - Link kết thúc bằng `.jpg` hoặc `.png`
3. Giữ link này để dán vào workflow ở Bước 5

---

## BƯỚC 3: Cập nhật .n8n\.env

Mở file:
```powershell
! notepad C:\Users\kt946\.n8n\.env
```

Thêm vào cuối file:
```env
# === AI Video Pipeline v2 ===
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
FAL_API_KEY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx:xxxxxxxxxx
FB_PAGE_ID=123456789012345
FB_PAGE_ACCESS_TOKEN=EAAxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TELEGRAM_ADMIN_CHAT_ID=987654321
TELEGRAM_BOT_TOKEN=1234567890:ABCDEFxxxxxxxxxxxxxxxxxxxxx
```

Lưu file → restart n8n:
```powershell
# Nhấn Ctrl+C trong terminal n8n, rồi chạy lại:
! npx n8n
```

---

## BƯỚC 4: Tạo Google Sheets

1. Vào https://sheets.google.com → tạo Spreadsheet mới
2. Đổi tên tab dưới: double-click `Sheet1` → gõ `VideoLog` → Enter
3. Điền headers vào hàng 1:

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| Timestamp | Script 60s | Video URL | Facebook ID | Audio File ID | Status |

4. Copy Sheet ID từ URL:
   ```
   https://docs.google.com/spreadsheets/d/[COPY_PHẦN_NÀY]/edit
   ```

---

## BƯỚC 5: Import và cấu hình workflow

### 5.1 Import
1. Mở http://localhost:5678
2. Click **+** → **"..."** góc trên phải → **Import from file**
3. Chọn: `C:\Users\kt946\ai-video-pipeline\workflows\ai-character-video-pipeline.json`

### 5.2 Gán Telegram Credential
Mở từng Telegram node → chọn credential **RungxanhBot**.
Các nodes cần gán: `📨 Trigger`, `📢 Notify`, `❌ Error: No Text`, `✅ Thành công`, `🚨 Thông báo lỗi`

### 5.3 Gán Google Drive Credential
1. Trong n8n → **Settings** → **Credentials** → **New** → chọn **Google Drive OAuth2 API**
2. Làm theo OAuth flow → đăng nhập Google
3. Mở node **"☁️ Upload to Google Drive"** → gán credential này
4. Mở node **"🔓 Make File Public"** → gán cùng credential đó

### 5.4 Gán Google Sheets Credential
1. Nếu đã có credential Google Sheets từ workflow khác → dùng lại
2. Mở node **"📊 Google Sheets: Log"** → chọn credential
3. Điền **Sheet ID** vào trường Document ID
4. Sheet Name: `VideoLog`

### 5.5 Thay Avatar URL
1. Mở node **"🔧 Extract Input"**
2. Tìm field `avatarImageUrl`
3. Thay `https://REPLACE_WITH_YOUR_AVATAR_IMAGE_URL.jpg` bằng link ImgBB của bạn

### 5.6 Cấu hình Error Workflow
1. Click ⚙️ (Settings) góc trên phải
2. **Error Workflow** → chọn workflow này
3. Save

---

## BƯỚC 6: Test

### Test nhanh (kiểm tra credential)
1. Click node **"🤖 GPT: Viết lại script"** → **Execute step**
2. Dán JSON test vào: `{"inputText": "Massage thư giãn tại Cabramatta"}`
3. Xem output có script 60 giây không

### Test toàn bộ
1. Toggle **Active** (góc trên phải) → ON
2. Gửi Telegram cho @RungxanhBot:
   ```
   Massage thư giãn chuyên nghiệp tại Sunrise Relax Massage Cabramatta. 
   Kỹ thuật truyền thống Việt Nam. Đặt lịch ngay hôm nay!
   ```
3. Quan sát n8n → **Executions** tab
4. Chờ ~3–10 phút → nhận Telegram thông báo

---

## Xử lý sự cố

### "OPENAI_API_KEY is not defined"
→ Kiểm tra `.n8n\.env` có key chưa → restart n8n

### Google Drive upload lỗi 403
→ Credential chưa có quyền Drive → re-authorize trong n8n Settings → Credentials

### Fal.ai trả về 422 "Unprocessable Entity"
→ Kiểm tra `avatar_image_url` có accessible không (mở trong browser)
→ Kiểm tra `audio_url` từ Google Drive có public không

### Facebook lỗi "Invalid OAuth access token"
→ Token 60 ngày đã hết → tạo Long-lived token:
```
GET https://graph.facebook.com/oauth/access_token
  ?grant_type=fb_exchange_token
  &client_id={APP_ID}
  &client_secret={APP_SECRET}
  &fb_exchange_token={SHORT_TOKEN}
```

### Timeout sau 10 phút
→ Nhận Telegram cảnh báo với `request_id`
→ Kiểm tra thủ công:
```
GET https://queue.fal.run/fal-ai/infinitalk/requests/{request_id}
Authorization: Key YOUR_FAL_KEY
```
→ Nếu FAILED: thử lại với audio URL khác (kiểm tra Google Drive public)

---

## Thêm TikTok sau (khi có approval)

Khi TikTok approve app của bạn:
1. Lấy Access Token qua OAuth
2. Thêm node `🎵 TikTok: Đăng video` sau node Facebook
3. Endpoint: `POST https://open.tiktokapis.com/v2/post/publish/video/init/`
4. Body: `{ post_info: { title, privacy_level: "PUBLIC_TO_EVERYONE" }, source_info: { source: "PULL_FROM_URL", video_url: videoUrl } }`
5. Thêm `TIKTOK_ACCESS_TOKEN` vào `.n8n\.env`
