# X Job Application Agent

An automated job application assistant that runs through **Telegram**. You upload your resume once, connect your Gmail account, and either let the bot scan X (Twitter) for software engineering jobs on a schedule or paste an X job link directly into the chat.

The bot reads the job post, checks how well it matches your background, writes a tailored application email, lets you preview or edit the email in Telegram, and sends it from **your own Gmail** with **your original PDF resume** attached.

> Looking for a quick list of all Telegram commands? See [COMMANDS.md](COMMANDS.md).  
> Want a step-by-step walkthrough? See [how_to_use.md](how_to_use.md) and [setup.md](setup.md).

---

## What Was Built (How It Works)

1. **Telegram Control Center ([`lib/telegram.ts`](lib/telegram.ts), [`app/api/telegram/route.ts`](app/api/telegram/route.ts))**
   - Everything happens in Telegram — no separate web dashboard needed.
   - Supports up to 20 invited users (`MAX_USERS`), plus an admin role (`ADMIN_CHAT_ID`) that manages invites, limits, and global pauses.

2. **Resume Parsing Without Redesigning Your CV ([`lib/parse-resume.ts`](lib/parse-resume.ts), [`lib/facts-versions.ts`](lib/facts-versions.ts))**
   - Upload your `.pdf` or `.docx` resume in Telegram.
   - The bot extracts your skills, projects, and experience into structured "Master Facts" (which you confirm with `/set years <N>` and `/accept`).
   - **Your original PDF is kept as-is** (including its original filename, e.g., `Jane_Doe_CV.pdf`). The AI never redesigns or fabricates a new resume PDF — it only writes the email text.

3. **Job Discovery & Smart Filtering ([`lib/x.ts`](lib/x.ts), [`lib/gates.ts`](lib/gates.ts), [`lib/fanout.ts`](lib/fanout.ts))**
   - **Scheduled X Search (`/api/cron/ingest`):** Periodically searches X for software hiring posts within a strict budget (`$20/month`, `300 reads/day` max).
   - **Direct X Links:** Paste any `x.com` or `twitter.com` job link into Telegram to process it right away.
   - **Author Thread Expansion:** Automatically reads follow-up replies from the original poster (ignoring spam replies from other accounts) to find contact emails or apply links.
   - **Quality & Safety Checks:** Verifies email addresses with regex and DNS MX lookups (with a Google DNS-over-HTTPS fallback), filters duplicates over a 30-day window, and flags suspicious/scam posts.
   - **Proceed on Flagged Posts:** If a post or draft is flagged (e.g., `high_scam_risk`, `low_fit`, or `unsupported_claims`), the bot asks you instead of silently dropping it — reply `/proceed <id>` to continue anyway or `/skip <id>` to discard.

4. **AI Extraction, Matching & Email Drafting ([`lib/groq.ts`](lib/groq.ts))**
   - **Default LLM:** Uses **Groq** (`openai/gpt-oss-120b`, falling back to `openai/gpt-oss-20b` and `qwen/qwen3.8-27b`).
   - **Automatic Fallback:** Automatically falls back to **Google Gemini** (`gemini-3.8-flash` / `gemini-3.5-flash` / `gemini-3.1-flash-lite`) if Groq is rate-limited or unavailable.
   - **Text-Only Extraction:** Reads post and thread text (skips post images for speed and reliability).
   - **Honesty Audit:** Scores your fit (`0–100`), drafts a concise email referencing only your verified facts, and runs a second AI check to catch exaggerated years, unlisted skills, or fake claims.

5. **Preview, Edit, and Confirm Before Sending ([`lib/telegram.ts`](lib/telegram.ts), [`lib/send.ts`](lib/send.ts))**
   - When you paste an X link, the bot shows the drafted email and asks before sending:
     - `/preview <id>` — View the full email (`To`, `Subject`, `Body`) and attached PDF filename.
     - `/edit <id> <changes>` — Tell the AI what to change and regenerate the email draft.
     - `/send <id>` — Send the email live from your Gmail with your PDF attached.
     - `/skip <id>` — Cancel/skip the application.
   - **Link/Form Jobs:** If the job asks you to apply through a website/form instead of email, the bot sends you a Telegram card with the apply link, a suggested cover note, and your PDF. Mark it done later with `/done <id>`.

6. **Send Safety & Gmail Integration ([`lib/gmail.ts`](lib/gmail.ts), [`lib/crypto.ts`](lib/crypto.ts), [`lib/send.ts`](lib/send.ts), [`lib/ramp.ts`](lib/ramp.ts))**
   - **Personal Gmail via OAuth 2.0:** Each user connects their own Gmail with `/connect`. Refresh tokens are encrypted in Postgres with **AES-256-GCM**.
   - **No Double-Sends:** Uses Postgres row locks (`SELECT ... FOR UPDATE`), unique pre-send `Message-ID` reservations in `send_attempts`, and Gmail Sent-folder reconciliation if a network error happens mid-send.
   - **Daily Ramp & Auto-Pause:** Sends can go out at any hour, paced by a safe daily cap (Stage 1: 3/day up to Stage 5: 20/day), per-domain limits, and automatic pausing if bounce rates exceed 5% or repeated send errors occur.

7. **Inbox Monitoring & Reply Drafts ([`lib/inbox.ts`](lib/inbox.ts))**
   - Scans your Gmail for recruiter replies and bounce notices (`mailer-daemon`).
   - Classifies replies (interview, assessment, question, rejection) and saves a suggested **Gmail Draft** for you to review and send yourself — it never auto-replies.
   - Creates a 7-day follow-up draft if an application hasn't received a reply.

---

## Tech Stack

| Part | Technology | What it does |
|---|---|---|
| **Framework** | Next.js 14 (App Router) | API routes for Telegram webhook, Gmail OAuth, and cron jobs |
| **Language** | TypeScript | Strict type checking + Zod schemas |
| **Database** | PostgreSQL (`pg`) | Stores users, jobs, applications, send locks, and encrypted tokens (works with Neon) |
| **AI Models** | Groq + Gemini fallback | Extracts job details, scores fit, writes & audits emails |
| **Job Source** | X API v2 | Searches recent hiring posts and expands author threads |
| **Email** | Google Gmail API (OAuth 2.0) | Sends applications and creates reply/follow-up drafts |
| **Bot UI** | Telegram Bot API | User commands, file uploads, previews, and alerts |
| **File Storage** | Vercel Blob (optional) or Postgres | Stores your uploaded PDF resume (inline base64 fallback when Blob token is unset) |

---

## Project Structure

```text
app/api/
  telegram/route.ts            # Telegram webhook endpoint
  oauth/gmail/start/route.ts   # Starts Google OAuth login
  oauth/gmail/callback/route.ts# Saves encrypted Gmail refresh token
  cron/
    ingest/route.ts            # Searches X for new hiring posts
    process/route.ts           # Extracts, matches, drafts, and verifies applications
    send/route.ts              # Reconciles uncertain sends and dispatches ready emails/links
    inbox/route.ts             # Checks Gmail for bounces and recruiter replies
    followups/route.ts         # Creates 7-day follow-up Gmail drafts
    summary/route.ts           # Daily Telegram summary and ramp stage upgrades

lib/
  applications.ts              # /skip, /proceed, /last, /drafts, /import helpers
  auth.ts                      # Cron bearer-token and Telegram webhook secret checks
  claims.ts                    # Lease-based job/application claiming for workers
  crypto.ts                    # AES-256-GCM encryption for Gmail tokens
  db.ts                        # Postgres pool, transactions, and event logging
  facts-versions.ts            # Pending/active/superseded resume facts versioning
  facts.ts                     # Facts merging and diff summaries
  fanout.ts                    # Matches extracted jobs to eligible users
  gates.ts                     # Scam, role, email regex, DNS MX (+ DoH), and dedupe gates
  gmail.ts                     # Gmail OAuth, MIME builder, send, drafts, and Sent search
  groq.ts                      # Groq primary + Gemini fallback LLM calls
  inbox.ts                     # Bounce handling and reply/follow-up drafting
  links.ts                     # Sends Telegram cards for link/form jobs and deadline reminders
  parse-resume.ts              # PDF/DOCX validation and text-to-facts parsing
  ramp.ts                      # Stage caps (3 → 20/day) and auto-pause rules
  schemas.ts                   # Zod schemas for jobs, matches, drafts, and facts
  send.ts                      # Serialized send locks, Gmail dispatch, and reconciliation
  telegram.ts                  # Telegram command router and message formatting
  users.ts                     # Invites, onboarding, settings, and account deletion
  x.ts                         # X API search and author thread expansion

scripts/
  poll.js                      # Local Telegram polling runner (`npm run bot`)
  pipeline.js                  # Local manual trigger for ingest/process/send (`npm run pipeline`)
```

---

## Documentation Index

- **[COMMANDS.md](COMMANDS.md)** — Quick reference of every Telegram command.
- **[how_to_use.md](how_to_use.md)** — Plain-English guide to running locally, deploying, and using the bot.
- **[setup.md](setup.md)** — Step-by-step Google Cloud OAuth, `.env`, and candidate onboarding guide.
- **[input_pipeline.md](input_pipeline.md)** — Technical walkthrough of X ingestion, filtering, AI extraction, matching, and drafting.
- **[output_pipeline.md](output_pipeline.md)** — Technical walkthrough of Telegram, Gmail OAuth, send safety, reconciliation, and inbox monitoring.

---

## Quick Verification

```bash
npm install
npx tsc --noEmit
npm test
```

*(Note: `npm run check` also runs `next build` and the PostgreSQL E2E suite in `e2e/` when local Postgres binaries are installed.)*
