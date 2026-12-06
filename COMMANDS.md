# Telegram Bot Commands

## Setup & Account
- `/start [code]` — Register (first user is admin; others need an invite code)
- `/agree` — Accept privacy terms and activate account
- `/connect` — Link your Gmail account
- `/disconnect` — Unlink Gmail
- `/status` — Show Gmail, cap, and queue status
- `/delete_me [confirm]` — Delete your account and data

## Resume
- *(Send `.pdf` or `.docx`)* — Parse resume and save PDF (keeps original filename)
- `/set years <N>` — Confirm years of experience
- `/set relocation yes|no` — Set relocation preference
- `/accept` — Activate pending resume
- `/reject` — Discard pending resume
- `/rollback` — Restore previous resume version

## Apply & Review
- *(Paste X/Twitter URL)* — Parse job post and draft email (asks before sending)
- `/preview <id>` — View full email draft and attached PDF name
- `/edit <id> <changes>` — Regenerate email draft with your changes
- `/send <id>` — Send the email via Gmail
- `/proceed <id>` — Approve a flagged post or application
- `/skip <id>` — Skip an application
- `/run` — Run send pass (admin: ingest + process + send)

## Queue & Controls
- `/pause` / `/resume` — Pause or resume sending
- `/cap <N>` — Set daily send cap
- `/reads <N>` — Set daily X post review cap
- `/links` — List waiting link applications
- `/done <id>` — Mark a link application as applied
- `/last` — Show last 5 sends
- `/drafts` — Show open Gmail reply/follow-up drafts
- `/resolve <id> sent|notsent` — Settle an uncertain send attempt
- `/import <email ...>` — Import past recipients (30-day dedupe)

## Admin Only
- `/invite` — Create an invite code
- `/users` — List all users
- `/suspend <user_id>` / `/unsuspend <user_id>` — Suspend or unsuspend a user
- `/limits <user_id> <cap> <reads>` — Set user cap/read ceilings
- `/admin xreads <N>` / `/admin threads <N>` — Set global X API caps
- `/admin ingest` — Run X ingest now
- `/admin pauseall` / `/admin resumeall` — Global emergency pause/resume
