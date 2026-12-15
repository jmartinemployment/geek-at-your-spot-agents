# Geek @ Your Spot LLC — Antigravity `/automation` Schedule Playbook

Use Antigravity's built-in `/automation` command (App or Web Remote Agents) to put your Employee Agents on a recurring weekly rhythm in Eastern Time (`America/New_York`). Every automation stays **draft-only** and starts paused in the **Automations** tab until you review permissions and flip it on.

---

## 1. Weekday Morning Inbox Triage (`inbox-admin`)
Run in chat:
```text
/automation Every weekday at 8:00 AM America/New_York, act as @inbox-admin using the inbox-triage skill. Scan the last 48 hours of Gmail for waiting clients and warm prospects, save a prioritized triage report with draft replies to ops/inbox/latest-triage.md, and never send any email automatically.
```

## 2. Weekly Money & Subscription Renewal Radar (`money-subscriptions`)
Run in chat:
```text
/automation Every Monday at 8:30 AM America/New_York, act as @money-subscriptions using the subscription-audit skill. Search Gmail for new receipts, invoices, price-increase notices, or upcoming renewals, update ops/finance/subscriptions-ledger.md and ops/finance/subscriptions.csv, and flag any charge due within 14 days or annual renewal within 30 days. Never cancel or modify any billing account.
```

## 3. Weekly Educational Content Batch (`social-marketing`)
Run in chat:
```text
/automation Every Friday at 9:00 AM America/New_York, act as @social-marketing using the social-content-engine skill. Review geekatyourspot.com Use Cases and this week's top practical small-business AI news, then draft next week's 7-day educational post pack for Instagram, Facebook, LinkedIn, and YouTube in marketing/social/next-week-plan.md for founder approval.
```

## 4. Monday Executive Briefing (`chief-of-staff`)
Run in chat:
```text
/automation Every Monday at 9:00 AM America/New_York, act as @chief-of-staff. Combine the latest reports from ops/inbox/, ops/finance/subscriptions-ledger.md, and marketing/social/ into a single 1-page founder briefing in ops/briefings/weekly-briefing.md highlighting Top 3 Priorities, Waiting Approvals, and Audience Growth Metrics.
```
