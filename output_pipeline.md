# Delivery, Telegram & Lifecycle Pipeline (`output_pipeline.md`)

This document explains how verified applications are reviewed in Telegram, safely sent through each user's Gmail account, tracked for bounces and replies, and protected by ramp caps and circuit breakers.

---

## End-to-End Delivery Flow

```text
  applications (status = 'ready' | 'link_ready')
         │
         ├──► [ Link / Form Route ('link_ready') ] ([`lib/links.ts`](lib/links.ts))
         │      • Sends Telegram card with apply link, cover note, and original PDF
         │      • Sends 48h deadline reminder if still unsubmitted
         │      • User marks applied with /done <id>
         │
         └──► [ Email Route ('ready') ] ([`lib/send.ts`](lib/send.ts))
                • For pasted X links: asks user to /preview, /edit, /send, or /skip
                • Locks user's send_state row (SELECT ... FOR UPDATE)
                • Checks pause flag, send spacing (2–8 min), daily ramp cap, domain cap
                • Reserves row in send_attempts with unique RFC Message-ID
                • Builds MIME email + attaches user's original PDF (with original filename)
                • Dispatches via Gmail API (users.messages.send)
                       │
                       ├──► 200 OK -> marks attempt & application 'sent'
                       ├──► 4xx error -> releases/fails attempt; pauses if auth lost
                       └──► 5xx / timeout -> marks 'send_unknown', pauses user,
                                             reconciles via Gmail Sent search
```

---

## Key Components

### 1. Telegram Bot & Review Flow ([`lib/telegram.ts`](lib/telegram.ts), [`app/api/telegram/route.ts`](app/api/telegram/route.ts))
- **Authentication & Rate Limiting:** Webhook validates `x-telegram-bot-api-secret-token`, deduplicates `update_id` in `telegram_updates`, ignores group chats, and rate-limits each chat to 30 updates/minute.
- **Invite-Only Access (`lib/users.ts`):** First chat to run `/start` becomes admin (`ADMIN_CHAT_ID`); other users join with a single-use `/invite` code and must accept privacy terms with `/agree`.
- **Interactive Review Before Sending:** When you paste an X job link, the bot does **not** auto-send the email. Instead, it shows the draft and lets you run:
  - `/preview <id>` — View the full email and attached PDF filename.
  - `/edit <id> <changes>` — Ask the AI to revise and regenerate the email.
  - `/send <id>` — Send live via your Gmail.
  - `/proceed <id>` — Approve a flagged post or application.
  - `/skip <id>` — Skip the application.

### 2. Gmail OAuth & Token Security ([`lib/gmail.ts`](lib/gmail.ts), [`lib/crypto.ts`](lib/crypto.ts))
- `/connect` creates a 10-minute state token in `oauth_states` and sends an OAuth link (`/api/oauth/gmail/start` → Google → `/api/oauth/gmail/callback`).
- Refresh tokens are encrypted with **AES-256-GCM** using `TOKEN_ENCRYPTION_KEY` before being stored in Postgres.
- `/disconnect` and `/delete_me` revoke the token with Google and wipe credentials.

### 3. Concurrency, Send Safety & Reconciliation ([`lib/send.ts`](lib/send.ts))
- **Always-On Sending:** Send-window and timezone restrictions are disabled so emails can be sent at any hour, while still enforcing spacing (`2–8` minutes between sends), daily stage caps, and per-domain limits (`< 2` sends/domain/day).
- **Zero Double-Sends:**
  - `send_state` is locked per user with `SELECT ... FOR UPDATE`.
  - A `send_attempts` row with a pre-generated RFC `Message-ID` is committed **before** calling Gmail.
  - If a crash or 5xx timeout leaves an attempt in `send_unknown`, sending pauses for that user and `/api/cron/send` searches Gmail Sent (`in:sent rfc822msgid:<id>`) to confirm whether it actually went out. If inconclusive after 30 minutes, the user is asked to settle it with `/resolve <id> sent|notsent`.

### 4. Inbox Monitoring & Draft-Only Replies ([`lib/inbox.ts`](lib/inbox.ts))
- **Bounce Scanner (`/api/cron/inbox`):** Detects `mailer-daemon` bounces, marks the matching application `bounced`, and alerts the user.
- **Reply Classifier & Drafter:** Classifies inbound replies (interview, assessment, question, rejection, auto-reply) using Groq/Gemini, saves a suggested **Gmail Draft** in the same thread (never auto-sent), and notifies the user on Telegram.
- **7-Day Follow-Ups (`/api/cron/followups`):** Creates a single follow-up Gmail draft in the original thread 7 days after sending if there has been no reply.

### 5. Ramp Schedule & Auto-Pause ([`lib/ramp.ts`](lib/ramp.ts), [`app/api/cron/summary/route.ts`](app/api/cron/summary/route.ts))
- **Ramp Stages:** Stage 1 (`3/day`) → Stage 2 (`5/day`) → Stage 3 (`10/day`) → Stage 4 (`15/day`) → Stage 5 (`20/day`), advancing automatically after clean active days without bounces or failures.
- **Auto-Pause Triggers:** Automatically pauses a user if bounce rate exceeds 5% (over the last 20 sends), 3 consecutive confirmed send failures occur, Gmail returns `401`/`403` auth loss, or an uncertain send occurs.
