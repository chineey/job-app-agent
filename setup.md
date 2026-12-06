# Setup Guide: Admin & Candidate Onboarding

This guide walks through setting up Google Cloud OAuth, configuring `.env`, and onboarding candidates onto the **X Job Application Agent**.

---

## 1. Google Cloud Console Setup (Gmail OAuth 2.0)

Each candidate sends applications directly from their own Gmail account using Google OAuth 2.0. While your Google Cloud app is in **Testing** mode, every candidate's Gmail address must be added to the **Test users** list.

### Enable the Gmail API
1. Open [Google Cloud Console](https://console.cloud.google.com/) and create or select a project.
2. Go to **APIs & Services → Library**, search for **Gmail API**, and click **Enable**.

### Configure the OAuth Consent Screen & Scopes
1. Go to **APIs & Services → OAuth consent screen**, select **External**, and click **Create**.
2. Fill in the app name (e.g. `Job Application Agent`) and your support/developer email.
3. Under **Scopes**, add:
   - `https://www.googleapis.com/auth/gmail.send`
   - `https://www.googleapis.com/auth/gmail.readonly`
   - `https://www.googleapis.com/auth/gmail.compose`

### Add Candidate Gmail Addresses as Test Users
> [!IMPORTANT]
> If a candidate's Gmail is not in **Test users**, `/connect` will fail with `Error 403: access_denied`.

1. Go to **APIs & Services → OAuth consent screen → Test users**.
2. Click **+ ADD USERS**, enter the candidate's exact Gmail address, and click **Save**.

### Create OAuth Credentials
1. Go to **APIs & Services → Credentials → + CREATE CREDENTIALS → OAuth client ID**.
2. Choose **Web application**.
3. Under **Authorized redirect URIs**, add:
   - Local: `http://localhost:3000/api/oauth/gmail/callback`
   - Deployed: `https://your-domain.vercel.app/api/oauth/gmail/callback`
4. Copy the **Client ID** and **Client Secret** into `.env`.

---

## 2. Environment Variables (`.env`)

Copy `.env.example` to `.env` and fill in your values:

```env
# Database & App URL
DATABASE_URL="postgres://username:password@host/dbname?sslmode=require"
APP_BASE_URL="http://localhost:3000"

# Security
CRON_SECRET="your-cron-secret"
# Generate with: node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
TOKEN_ENCRYPTION_KEY="your-32-byte-base64-key"

# Telegram Bot
TELEGRAM_BOT_TOKEN="123456789:ABC..."
TELEGRAM_WEBHOOK_SECRET="your-telegram-webhook-secret"
ADMIN_CHAT_ID="123456789"
MAX_USERS="20"

# Google OAuth (Gmail)
GMAIL_CLIENT_ID="your-client-id.apps.googleusercontent.com"
GMAIL_CLIENT_SECRET="your-client-secret"
GOOGLE_REDIRECT_URI="http://localhost:3000/api/oauth/gmail/callback"

# AI Models (Groq primary + Gemini fallback)
GROQ_API_KEY="gsk_..."
GROQ_MODEL="openai/gpt-oss-120b"
GEMINI_API_KEY="AIza..."
GEMINI_MODEL="gemini-3.8-flash"

# X (Twitter) API v2
X_BEARER_TOKEN="your-x-bearer-token"
X_MONTHLY_BUDGET_USD="20"
X_MAX_DAILY_READS="300"

# Optional Blob Storage (leave empty to store uploaded PDFs in Postgres)
BLOB_READ_WRITE_TOKEN=""
```

---

## 3. Step-by-Step Candidate Onboarding

1. **Admin creates an invite code:** Send `/invite` in Telegram to generate a single-use code (the first user to run `/start` becomes the admin automatically).
2. **Admin whitelists the candidate's Gmail:** Add their Gmail under **Test users** in Google Cloud Console.
3. **Candidate joins:** Candidate sends `/start <code>` in Telegram, then `/agree` to accept the privacy notice.
4. **Candidate uploads resume:** Candidate sends their `.pdf` (or `.docx`) resume file in Telegram.
   - PDFs are checked for page count and selectable text (not scanned images or encrypted).
   - The original PDF file and filename are saved so it can be attached unchanged when applying.
5. **Candidate confirms facts:**
   - `/set years <N>` *(required before `/accept`)*
   - `/set relocation yes|no` *(optional)*
   - `/accept` to activate the profile.
6. **Candidate connects Gmail:** Candidate runs `/connect`, opens the returned link in a browser (on the PC running the server if using `localhost:3000`), and approves Gmail access. The encrypted refresh token is stored in Postgres.
7. **Ready to apply:** New accounts start at Ramp Stage 1 (up to 3 sends/day, no send-window restriction). Paste any X job URL in Telegram to draft an application and `/preview`, `/edit`, `/send`, or `/skip` it.

---

## 4. Common Troubleshooting

- **`Error 403: access_denied` on `/connect`:** The Gmail address is missing from Google Cloud Console → **OAuth consent screen → Test users**.
- **`localhost:3000` link from `/connect` won't load on phone:** `localhost` on a phone refers to the phone itself. Open the link in a browser on the PC running `npm run dev` (or use a public tunnel/deployment URL for `APP_BASE_URL`).
- **Missing refresh token on reconnect:** Revoke the app at [myaccount.google.com/connections](https://myaccount.google.com/connections) and run `/connect` again.
- **Resume upload rejected:** Export the resume as a selectable-text PDF or `.docx` (under 5 MB, 1–2 pages).
