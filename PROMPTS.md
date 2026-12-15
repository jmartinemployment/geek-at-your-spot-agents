# Antigravity Employee Agents — Viewer Prompt Pack & Challenges

Companion prompt sheet for the free YouTube training module **"Antigravity Employee Agents"** by **Geek @ Your Spot LLC** (`https://geekatyourspot.com`).

---

## Prompt 1 — Hire Your Chief of Staff (Interview Mode)
Paste this into a fresh Antigravity workspace to design an AI team tailored to **your** business:

```text
I want to build a team of Antigravity Employee Agents for my business ([YOUR BUSINESS NAME]).
My first hire is a Chief of Staff.

Step into the role of my incoming Chief of Staff and interview me ONE question at a time about:
1. My work and how I make money
2. What eats up my week and falls through the cracks
3. My 90-day goals and biggest problems
4. My tools and safety boundaries

Do not suggest any bots yet—wait until you have interviewed me (4–5 questions total, one per message), then recommend 2 to 3 specialized Employee Agents with a clear Long-Term Goal and First Task for each.
```

## Prompt 2 — Scaffold Your `.agents/` Team & Guardrails
```text
/plan Based on our interview, design and create my Antigravity Employee Agents workspace:
1. A root AGENTS.md operating manual with my brand voice and strict draft-only safety guardrails (never send emails, publish posts, or cancel/pay bills without my approval).
2. Custom agents in .agents/agents/ (with mainAgent: true and subagent: true):
   - chief-of-staff.md
   - inbox-admin.md
   - money-subscriptions.md
   - social-marketing.md
3. One focused SKILL.md runbook in .agents/skills/ for each specialist employee.
```

## Prompt 3 — Run Your Social Media Bot's First Task
```text
Act as @social-marketing using the social-content-engine skill. Read my services/use cases at [YOUR WEBSITE URL] and draft a 7-day educational social media content pack for Instagram, Facebook, LinkedIn, and YouTube introducing our services with zero pushy sales fluff. Save it to marketing/social/week-01.md for my approval.
```

## Prompt 4 — Schedule Recurring Runs with `/automation`
```text
/automation Every weekday at 8:00 AM America/New_York, act as @inbox-admin using the inbox-triage skill. Scan the last 48 hours of Gmail, list any clients waiting on a reply, and save approval-ready draft replies to ops/inbox/latest-triage.md. Never send any email automatically.
```

---

## Make It Yours — 3 Viewer Challenges
1. **Quick Tweak (5 min):** Edit one draft reply from `@inbox-admin`, then run `/learn` so it permanently remembers your exact sign-off, tone, and booking link.
2. **Intermediate (15 min):** Add a 4th employee—`.agents/agents/news-scout.md`—that runs every Sunday night via `/automation` and hands 3 practical industry AI news angles directly to `@social-marketing`.
3. **Stretch (30 min):** Run a Monday morning `/swarm` where `@inbox-admin`, `@money-subscriptions`, and `@social-marketing` run in parallel and report back to `@chief-of-staff` to build a 1-page Executive Briefing with `/generative_ui`.
