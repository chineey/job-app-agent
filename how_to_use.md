# How to Use the Job App Agent

This guide explains in plain English how to run the app on your computer, how to deploy it online, and how to use it on Telegram.

---

## 1. Running Locally on Your Computer

You only need two terminal windows to run everything locally.

### First-time setup
1. Install dependencies:
   ```bash
   npm install
   ```
2. Fill in your `.env` file (`DATABASE_URL`, `GROQ_API_KEY`, `GEMINI_API_KEY`, `X_BEARER_TOKEN`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET`, `CRON_SECRET`, `TOKEN_ENCRYPTION_KEY`, and your Google Gmail OAuth keys).  
   - Leave `BLOB_READ_WRITE_TOKEN=""` empty if you want uploaded PDFs stored directly in Postgres without Vercel Blob.
3. Make sure your database tables exist by running `schema.sql` in your Postgres / Neon SQL Editor (or `psql "$DATABASE_URL" -f schema.sql`).

### Start the app (2 terminals)
- **Terminal 1 — Start the Next.js server:**
  ```bash
  npm run dev
  ```
  Wait until you see `Ready`. Keep this window open.

- **Terminal 2 — Start the Telegram local listener:**
  ```bash
  npm run bot
  ```
  This polls Telegram for your messages and forwards them to `http://localhost:3000/api/telegram`. Keep this window open too.

### Useful terminal commands
- **Run a full ingest + process + send pass right now:**
  ```bash
  npm run pipeline
  ```
- **Run typecheck and unit tests:**
  ```bash
  npx tsc --noEmit
  npm test
  ```

> **Important:** `npm run bot` disables any live Telegram webhook so your local PC receives messages. When switching back to a deployed site, stop `npm run bot` and re-register the webhook (see below).

---

## 2. Running After You Deploy (Vercel + Postgres/Neon)

Once deployed (for example, `https://your-app.vercel.app`), do these 4 steps once:

1. **Set Environment Variables** in your hosting dashboard, updating these two URLs to your live domain:
   - `APP_BASE_URL` = `https://your-app.vercel.app`
   - `GOOGLE_REDIRECT_URI` = `https://your-app.vercel.app/api/oauth/gmail/callback`
2. **Update Google Cloud Console → Credentials → OAuth Client:**
   - Add `https://your-app.vercel.app/api/oauth/gmail/callback` under **Authorized redirect URIs**.
   - Make sure every user's Gmail address is listed under **OAuth consent screen → Test users** (while the app is in Testing mode).
3. **Point Telegram to your live site** (stop `npm run bot` first):
   ```bash
   curl -F "url=https://your-app.vercel.app/api/telegram" \
        -F "secret_token=<YOUR_TELEGRAM_WEBHOOK_SECRET>" \
        https://api.telegram.org/bot<YOUR_TELEGRAM_BOT_TOKEN>/setWebhook
   ```
4. **Set up Cron Jobs** (e.g., via cron-job.org or Upstash QStash) calling these `GET` endpoints with header `Authorization: Bearer <YOUR_CRON_SECRET>`:

| URL | Suggested Schedule | What it does |
|---|---|---|
| `/api/cron/ingest` | Every 2 hours | Finds new software job posts on X |
| `/api/cron/process` | Every 10 minutes | Extracts details, scores fit, writes emails & verifies claims |
| `/api/cron/send` | Every 10 minutes | Sends ready emails & dispatches link cards |
| `/api/cron/inbox` | Every 2 hours | Checks Gmail for bounces & recruiter replies |
| `/api/cron/followups` | Once a day | Drafts 7-day follow-ups for unanswered applications |
| `/api/cron/summary` | Every hour | Sends daily summaries & updates ramp stages |

---

## 3. Using the Bot on Telegram

### First-time onboarding
1. **Ask the admin (before connecting Gmail):**
   - Ask them to **add your Gmail address as a Test User** in Google Cloud Console (otherwise Google blocks `/connect`).
   - Ask them for a **one-time invite code** (the first user to send `/start` becomes the admin and can generate codes with `/invite`).
2. **Join the bot:** Send `/start <invite-code>` (or `/start` if you are the first user).
3. **Accept the privacy notice:** Send `/agree`.
4. **Upload your resume:** Send your `.pdf` (or `.docx`) resume file directly in Telegram (under 5 MB). Your original PDF and filename are saved so the bot attaches that exact file when applying.
5. **Confirm your experience:**
   - `/set years <number>` (required, e.g. `/set years 3`)
   - `/set relocation yes` or `/set relocation no` *(optional)*
6. **Activate your profile:** Send `/accept`.
7. **Connect your Gmail:** Send `/connect`, open the link **on the same PC running the server** (if using `localhost:3000`), and sign in with your whitelisted Gmail.

### Applying to jobs
- **Paste any X (Twitter) job link** into the Telegram chat. The bot reads the post, scores your fit, writes the email, and asks what you want to do:
  - `/preview <id>` — View the full email draft and attached PDF filename.
  - `/edit <id> <changes>` — Ask the AI to rewrite/adjust the email draft.
  - `/send <id>` — Send the email from your Gmail with your uploaded PDF attached.
  - `/skip <id>` — Skip this job.
- **If a post or draft is flagged** (for example, `high_scam_risk`, `low_fit`, or `unsupported_claims`), the bot asks you instead of silently dropping it:
  - Reply `/proceed <id>` to continue anyway, or `/skip <id>` to discard.
- **If the job uses an external application link/form**, the bot sends you a card with the apply link, a suggested cover note, and your PDF. After you apply on the site, reply `/done <id>`.

For the full list of commands, see [COMMANDS.md](COMMANDS.md).
