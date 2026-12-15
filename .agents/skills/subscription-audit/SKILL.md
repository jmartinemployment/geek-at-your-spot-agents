---
name: subscription-audit
description: >-
  Runbook for searching inboxes for receipts, renewal notices, invoices, and
  bills; building a normalized subscription ledger (Markdown + CSV); and
  flagging upcoming due dates, renewals, and unused software spend.
---

# Money & Subscriptions Audit Runbook

## Prerequisites
- Connected Gmail plugin (`gmail` CLI) or exported billing emails/CSV statements in `ops/finance/raw/`.
- Never fabricate charges, dates, or vendors—every row must cite an actual email or receipt.

## Search Queries (Gmail)
Run targeted read-only searches across the last 12 months:
1. `subject:(receipt OR invoice OR "payment confirmation" OR "thank you for your payment") newer_than:365d`
2. `subject:(renewal OR "auto-renew" OR "upcoming charge" OR "subscription" OR "trial ending") newer_than:365d`
3. `subject:("past due" OR "payment failed" OR "action required" OR "price increase") newer_than:90d`

## Procedure
1. **Normalize Vendors:** Deduplicate multiple receipts from the same vendor into one subscription record.
2. **Extract Core Fields:** Vendor, Category, Amount, Cadence (`Monthly` / `Annual` / `Usage`), Annualized Cost, Last Charge Date, Estimated Next Renewal Date, Payment Method hint (if shown), Evidence (`Date + Email Subject`).
3. **Flag Risks & Savings:**
   - **Due Soon (≤14 days)** or **Annual Renewal Soon (≤30 days)**
   - **Price Increases / Failed Payments**
   - **Duplicate / Overlapping Tools** (e.g., multiple AI writers, schedulers, or hosting accounts)
   - **Review for Cancellation** (tools with zero recent usage context)
4. **Write Outputs:**
   - Human-readable dashboard: `ops/finance/subscriptions-ledger.md`
   - Spreadsheet-ready export: `ops/finance/subscriptions.csv`

## Guardrail
- Never cancel a subscription, click billing links, or issue payments. Present a clear **"Keep / Downgrade / Cancel"** checklist for founder sign-off.
