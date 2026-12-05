# ChurnLens — Churn-Risk Radar & Retention Playbooks for Small SaaS Teams

**One-line pitch:** ChurnLens watches how every customer actually uses your product, flags the ones quietly drifting away weeks before they cancel, and hands you the exact save play to run for each one.

## Problem & Target Users

Small SaaS teams lose 5–10% of their customers every month and usually find out only when the cancellation email lands — too late to do anything about it. Enterprise churn tools (Gainsight, Totango, ChurnZero) cost $1,000+/month and take weeks to set up, so teams under ~50 employees either build a spreadsheet they never maintain or fly blind.

**Target users:**
- Solo founders and 2–10 person SaaS teams with $5k–$200k MRR who feel churn but can't see it coming
- Customer-success leads at early-stage B2B SaaS companies who need a daily "who needs attention today" list, not another dashboard
- Indie hackers running subscription products (Stripe-based) who want a 10-minute setup, not a data warehouse project

## Tech Stack

- **Next.js 15 (App Router, TypeScript)** — one codebase for the marketing site, dashboard, and API; server components keep the UI fast and SEO-friendly.
- **PostgreSQL + Prisma** — relational data fits customers, subscriptions, and events perfectly; Prisma migrations make schema changes safe for a solo dev.
- **Stripe Billing (API + webhooks)** — the source of truth for subscriptions, MRR, and cancellations; webhooks keep churn state in sync without polling.
- **Segment-style event ingestion (simple REST endpoint + tiny JS SDK)** — a single `track()` call captures logins, feature usage, and key actions without forcing users onto a heavy third-party SDK.
- **BullMQ + Redis** — background jobs compute risk scores nightly and send digest emails without blocking the request cycle.
- **Tailwind CSS + shadcn/ui** — a professional dashboard look in days, not weeks, with accessible components out of the box.
- **Resend** — transactional email (daily risk digest, save-play reminders) with a generous free tier.
- **Vercel (hosting) + Upstash Redis** — zero-ops deployment and a serverless-friendly queue backend.
- **Vitest + Playwright** — unit tests for the scoring engine, end-to-end tests for the onboarding and billing flows.

## Architecture Overview

```
Customer's app ──JS SDK──▶ Ingest API (/api/events)
Stripe ──webhooks──▶ Billing sync worker ──▶ PostgreSQL
                                                    │
                              Nightly scoring job (BullMQ)
                                                    ▼
                         Risk engine: recency × frequency ×
                         depth of usage + payment health
                                                    ▼
              Dashboard (risk list, customer timeline, playbooks)
                                                    ▼
                    Digest email (Resend) + Slack alerts
```

- **Ingestion layer:** a lightweight JS snippet (`<script src="https://cdn.churnlens.app/lens.js">`) sends events with a customer id; the API validates, dedupes by event id, and stores raw events. No PII is stored beyond what the customer already has.
- **Scoring engine:** a transparent, explainable rules engine (not a black-box model) computes a 0–100 risk score per customer each night from usage recency, feature breadth, seat utilization, support-ticket sentiment, and payment failures. Every score ships with its top 3 contributing reasons so teams trust it.
- **Playbook engine:** risk bands map to concrete, editable playbooks ("usage dropped 60% → send the new-feature walkthrough + offer a 15-min call"), each with email templates and a checklist.
- **Multi-tenancy:** every workspace is isolated by `workspace_id` on every query; API keys are scoped per workspace and can be rotated.

## MVP Feature List (Prioritized)

**P0 — must ship:**
1. Workspace signup + Stripe Connect/Billing link (import subscriptions and MRR in one click)
2. JS SDK + REST event ingestion (login, feature_used, and custom events)
3. Nightly risk scoring with explainable reasons ("last active 18 days ago", "used 1 of 6 core features")
4. Risk dashboard: sortable customer list (Healthy / At Risk / Critical), risk trend sparkline per customer
5. Customer timeline: every event, payment, and ticket in one chronological view
6. Daily email digest: "3 customers need attention today" with direct links

**P1 — right after launch:**
7. Save playbooks: templated outreach sequences per risk band, with one-click send via Resend
8. Slack alerts for Critical customers
9. Saved segments and CSV export for the success team
10. In-app onboarding checklist + sample data mode so a trial feels alive in 5 minutes

**P2 — v1.1:**
11. Health-score goals per plan tier (different usage baselines for Free vs Pro)
12. Cancellation survey + "save offer" flow that feeds back into the score
13. Simple revenue-at-risk forecast ("$2,340 MRR at risk this month")

## Data Model

**Workspace** — `id, name, slug, plan (free|starter|growth), stripe_customer_id, created_at`
**User** — `id, workspace_id, email, name, role (owner|member), created_at`
**Customer** (the SaaS company's end customer) — `id, workspace_id, external_id, email, company_name, plan_name, mrr_cents, status (active|trialing|past_due|canceled), created_at, canceled_at`
**Subscription** — `id, customer_id, stripe_subscription_id, plan_name, mrr_cents, current_period_end, cancel_at_period_end, status`
**Event** — `id, workspace_id, customer_id, event_type (login|feature_used|custom), event_name, properties (jsonb), occurred_at, dedupe_key (unique)`
**RiskScore** — `id, customer_id, score (0–100), band (healthy|at_risk|critical), reasons (jsonb array of {code, label, weight}), computed_at`
**Playbook** — `id, workspace_id, name, trigger_band, trigger_conditions (jsonb), steps (jsonb: ordered actions + email templates), is_active`
**PlaybookRun** — `id, playbook_id, customer_id, status (in_progress|completed|skipped), current_step, started_at, completed_at`
**Alert** — `id, workspace_id, customer_id, type (digest|critical), channel (email|slack), sent_at`

## Seed / Initial Data

A demo workspace **"Acme Metrics"** (a fictional 40-customer analytics SaaS, $12k MRR) ships with sample data so a trial user sees a living product immediately:

- **Customers (sample of 6):**
  - `Northwind Traders` — Pro plan, $249/mo, last active 2h ago, 5/6 features used → **Healthy, score 12**
  - `Initech LLC` — Pro plan, $249/mo, last active 18 days ago, 1/6 features used, 2 failed payments → **Critical, score 87** ("last active 18 days ago", "2 failed payments in 30 days", "used 1 of 6 core features")
  - `Hooli Inc.` — Team plan, $499/mo, usage down 55% vs last month, 1 support ticket open 9 days → **At Risk, score 64**
  - `Pied Piper` — Starter plan, $49/mo, trial ends in 3 days, invited 0 teammates → **At Risk, score 58**
  - `Stark Industries` — Team plan, $499/mo, daily active, all 6 features, seats 8/10 → **Healthy, score 8**
  - `Globex Corp` — Pro plan, $249/mo, canceled last week after 11 months (kept for the churned-customer view, with exit survey: "too expensive for our usage")
- **Events (sample):** `login`, `dashboard_viewed`, `report_exported`, `invite_sent`, `integration_connected`, `api_key_created` — 30 days of history per customer, generated with a realistic decay pattern for the at-risk accounts.
- **Playbooks (3 pre-built):**
  - "Re-engage the quiet account" (At Risk): day 1 — personalized check-in email; day 3 — new-feature walkthrough link; day 7 — offer a 15-min success call.
  - "Save the critical account" (Critical): immediately — Slack alert to the owner; day 1 — founder outreach email with a save offer; day 3 — pause-billing option.
  - "Convert the trial" (Trial, day 3): in-app nudge + email with the 3 most-used features by similar customers.

## Build Roadmap (4 Weeks)

- **Week 1 — Foundation:** scaffold Next.js + Prisma + auth (Clerk or NextAuth); Stripe Billing connect + webhook sync for subscriptions and MRR; workspace + customer list pages; deploy a staging URL.
- **Week 2 — Ingestion & Scoring:** JS SDK + `/api/events` endpoint with dedupe; event timeline UI; rules-based scoring engine (recency, frequency, depth, payment health) with explainable reasons; nightly BullMQ job.
- **Week 3 — Dashboard & Alerts:** risk list with bands, filters, and sparklines; customer detail timeline; daily digest email via Resend; sample-data demo mode for trials.
- **Week 4 — Playbooks & Polish:** playbook CRUD + templated steps + one-click send; Slack webhook alerts; onboarding checklist; landing page, pricing page, and docs; closed beta with 5 real SaaS friends, fix the top 10 friction points, launch on Product Hunt.

## Monetization Angle

Freemium with usage-based tiers: a free plan covers 1 workspace and up to 100 customers (enough for an indie hacker to feel the value), Starter at $49/mo covers 500 customers with playbooks and Slack alerts, and Growth at $129/mo covers 2,000 customers with revenue-at-risk forecasting and unlimited playbook runs. The pitch writes itself — saving a single $249/mo customer pays for five months of Starter — so pricing is anchored to the MRR the product protects, not to seats or dashboards. A 14-day trial of Growth with the demo workspace pre-loaded removes the empty-dashboard problem that kills most analytics trials.
