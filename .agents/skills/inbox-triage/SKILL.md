---
name: inbox-triage
description: >-
  Runbook for scanning the last 14 days of email, separating waiting clients
  and warm leads from noise, flagging urgent items, and drafting approval-ready
  replies without sending any email automatically.
---

# Inbox Triage & Waiting-Client Reply Runbook

## Prerequisites
- Confirm Gmail plugin (`gmail` CLI) or an exported inbox folder is available.
- If Gmail is not connected, stop and notify the founder to connect the Gmail plugin before attempting to read messages.

## Procedure
1. **Fetch Recent Threads:** Query messages received over the last **14 days** (`newer_than:14d`), excluding obvious spam/trash.
2. **Identify Unanswered Human Threads:**
   - Filter out automated notifications, marketing newsletters, and no-reply addresses.
   - Check whether the last message in the thread was sent by someone other than the founder.
3. **Score & Bucket:**
   - **P0 (Urgent / Client Waiting):** Active clients, consultation requests, invoice/project questions, or anything awaiting a response >24 hours.
   - **P1 (Important This Week):** Partners, vendors, or warm networking threads.
   - **P2 (Finance/Billing Handoff):** Receipts, invoices, renewals → log sender + subject for `money-subscriptions`.
   - **P3 (Noise):** Bulk senders and newsletters → tally top repeat senders for quick unsubscribe.
4. **Draft Replies (Approval-Only):**
   - For every P0 and P1 thread, draft a brief, warm, direct reply in Geek @ Your Spot LLC's voice.
   - Never send emails automatically. Save all drafts to `ops/inbox/YYYY-MM-DD-triage.md` (and optionally create Gmail drafts only when explicitly requested).

## Output Template (`ops/inbox/YYYY-MM-DD-triage.md`)
- Executive Summary (counts per bucket + top 3 urgent actions)
- Waiting Clients Table (`Sender | Subject | Received | Days Waiting | Priority`)
- Ready-to-Approve Reply Drafts (one section per thread)
- Top Unsubscribe Candidates
