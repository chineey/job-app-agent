# Intake & Drafting Pipeline (`input_pipeline.md`)

This document explains how the app discovers job posts on X (or from a link you paste in Telegram), checks whether they are real and safe, scores how well they match your resume, and writes an honest application email.

---

## End-to-End Flow

```text
  Scheduled X Search (/api/cron/ingest)      Paste X Link in Telegram
                  │                                     │
                  └──────────────► jobs (found) ◄───────┘
                                        │
                          1. Author-Only Thread Expansion
                                        │
                          2. AI Extraction (Groq -> Gemini fallback, text-only)
                                        │
                          3. Shared Gates (role, scam check, email regex, DNS MX + DoH, dedupe)
                             └─ if flagged -> asks user (/proceed <id>)
                                        │
                          4. Fan-Out to Eligible Users (30-day contact dedupe, read cap)
                                        │
                          5. Fit Scoring (0-100 vs active Master Facts)
                             └─ if below threshold -> flagged (can /proceed <id>)
                                        │
                          6. Email Drafting (uploaded PDF kept as-is; AI writes email only)
                                        │
                          7. Truth Verification Audit (checks for exaggerated claims)
                             └─ if flagged -> asks user (/proceed <id> or /skip <id>)
                                        │
                        applications (ready | link_ready) -> User /preview, /edit, /send
```

---

## Key Components

### 1. Post Discovery & Thread Expansion ([`lib/x.ts`](lib/x.ts), [`app/api/cron/ingest/route.ts`](app/api/cron/ingest/route.ts))
- **Scheduled Ingest (`GET /api/cron/ingest`):** Queries X API v2 for recent English software hiring posts, filters out posts without apply signals, tracks `x_last_since_id` in `global_settings`, and enforces monthly (`$20`) and daily (`300 reads/day`) spend caps.
- **Manual X Link (`lib/telegram.ts`):** Pasting an `x.com` or `twitter.com` status URL fetches that specific post immediately.
- **Author-Only Thread Expansion:** If the post hints at a thread (`🧵`, `1/`, `in thread`, `see below`), the bot fetches follow-up replies **only from the original author** (`author_id`), ignoring spam replies from strangers.

### 2. AI Extraction, Matching & Drafting ([`lib/groq.ts`](lib/groq.ts))
- **Provider Order:** Uses **Groq** first (`openai/gpt-oss-120b` → `openai/gpt-oss-20b` → `qwen/qwen3.8-27b`) and falls back to **Google Gemini** (`gemini-3.8-flash` → `gemini-3.5-flash` → `gemini-3.1-flash-lite`) if Groq is rate-limited (`429`), unavailable, or fails.
- **Text-Only Extraction (`extractJobDetails`):** Reads post and thread text (intentionally skips post images) and extracts role, company, location, remote status, requirements, deadline, apply method (`email` / `link` / `form` / `dm`), and scam risk.
- **Fit Scoring (`matchCandidate`):** Compares job requirements against the user's active Master Facts (`0–100` score, missing skills, and years gap).
- **Email-Only Drafting (`tailorApplication` & `regenerateApplicationDraft`):**
  - Always runs in `uploaded` mode — **never redesigns or generates a new PDF resume**.
  - Writes a concise subject, opening, project fit, gap note, and optional cover note for link posts.
  - `regenerateApplicationDraft` lets the user request changes via `/edit <id> <instructions>` in Telegram.
- **Truth Verification (`verifyApplication`):** A second AI pass checks the drafted email against Master Facts to catch unlisted skills, inflated years of experience, or unauthorized visa/work claims.

### 3. Quality Gates & Flagging ([`lib/gates.ts`](lib/gates.ts), [`lib/applications.ts`](lib/applications.ts))
- **Round 1 Shared Gates (`evaluateSharedGates`):**
  - Checks `is_job` and `is_software_role`.
  - Checks `scam_risk === 'low'`.
  - Checks deadline hasn't passed.
  - For `email` jobs: extracts contact email via regex, blocks disposable domains, and verifies domain MX records via `dns.resolveMx` with a Google DNS-over-HTTPS (`dns.google`) fallback.
  - Deduplicates similar postings over a 30-day window.
- **User Override (`/proceed <id>`):**
  - If a job is flagged (e.g. `high_scam_risk`) or an application is flagged (`low_fit` or `unsupported_claims`), the bot notifies the user and lets them reply `/proceed <id>` to continue anyway or `/skip <id>` to discard.

### 4. Resume Parsing & Storage ([`lib/parse-resume.ts`](lib/parse-resume.ts), [`lib/facts-versions.ts`](lib/facts-versions.ts))
- Validates uploaded `.pdf` and `.docx` files (5 MB limit, magic bytes, page limit, selectable text).
- Parses text into `MasterFacts` as a `pending` version until the user confirms years (`/set years <N>`) and runs `/accept`.
- Preserves the uploaded PDF's **original filename** in Vercel Blob or an inline `data:application/pdf;name=...;base64,...` URL in Postgres.
