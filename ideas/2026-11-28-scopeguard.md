# ScopeGuard — Scope-Creep Tracker for Freelancers

**One-line pitch:** ScopeGuard turns every "just one small change…" into a logged, priced, and billable scope decision — so freelancers stop working for free.

## Problem & target users

Freelancers lose 10–20 unpaid hours per project to scope creep: clients ask for "one quick tweak," the tweak becomes a feature, and the freelancer absorbs the cost because pushing back feels awkward and unprofessional. There is no lightweight tool that sits between the contract and the invoice to make scope visible.

**Target users:**
- Solo freelancers and small studios (web dev, design, writing, consulting) who bill per project
- Project-based agencies that want a paper trail for change requests
- Clients who genuinely want transparency about what a change costs

## Tech stack

- **Next.js 15 (App Router, TypeScript)** — one framework for the dashboard, marketing page, and API; fast to ship solo.
- **PostgreSQL + Prisma** — relational data (projects, changes, invoices) with type-safe queries.
- **Clerk** — auth, teams, and billing-ready user management without building it from scratch.
- **Tailwind CSS + shadcn/ui** — professional dashboard UI fast, with accessible components out of the box.
- **Resend** — transactional email for change-order approvals and weekly scope digests.
- **Stripe** — subscriptions (Pro) and one-click invoicing for approved change orders.
- **Vercel** — zero-config hosting with preview deployments for every PR.
- **Vitest + Playwright** — unit tests for the pricing math, E2E tests for the approval flow.

## Architecture overview

```
┌──────────────┐   ┌──────────────────────┐   ┌──────────────┐
│  Next.js app │──▶│  API routes (tRPC)   │──▶│  PostgreSQL  │
│  (dashboard  │   │  + Prisma            │   │  (Neon)      │
│  + marketing)│   └──────────────────────┘   └──────────────┘
└──────┬───────┘            │  ▲
       │                    │  │
       ▼                    ▼  │
┌──────────────┐   ┌──────────────────────┐
│  Stripe      │   │  Resend (email)      │
│  (billing +  │   │  (approvals, digests)│
│  invoicing)  │   └──────────────────────┘
└──────────────┘
```

- **Multi-tenant by workspace:** each freelancer (or studio) owns workspaces; clients are invited per project with a magic-link, no account required.
- **Change-request pipeline:** `logged → estimated → sent to client → approved / declined → invoiced`. Every transition is timestamped and auditable.
- **Pricing engine:** each change gets an estimate (hours × hourly rate, or flat fee) plus an optional "free allowance" per project (e.g. 2 hours of goodwill tweaks).
- **Client portal:** a public, tokenized link per project where the client sees the original scope, the change log, and can approve/decline with one click — no login friction.
- **Email-first approvals:** clients who never open the portal still get approve/decline buttons inside the email (signed action links).

## MVP feature list (prioritized)

1. **P0 — Projects & scope baseline:** create a project, paste or type the agreed scope as a checklist, set hourly rate and free-change allowance.
2. **P0 — Change log:** add a change request in under 30 seconds (title, description, who asked, estimated hours); auto-computed cost shown instantly.
3. **P0 — Client approval flow:** send a change order by email; client approves/declines via signed link; status updates in real time.
4. **P0 — Scope dashboard:** per-project "scope health" — original budget vs. added hours, approved vs. pending vs. declined, money recovered.
5. **P1 — Change-order invoices:** one-click Stripe invoice for approved changes; mark paid, export PDF.
6. **P1 — Templates:** reusable scope checklists for common project types (landing page, e-commerce, brand identity).
7. **P1 — Weekly digest:** auto-email summarizing this week's changes and pending approvals.
8. **P2 — Integrations:** import scope from a Notion page or Google Doc; Slack notification on client approval.
9. **P2 — Team workspaces:** invite collaborators, per-member roles, shared rate cards.

## Data model

- **User** — id, name, email, hourlyRateDefault, currency, plan (free/pro)
- **Workspace** — id, ownerId, name, slug
- **Project** — id, workspaceId, name, clientName, clientEmail, status (active/completed/archived), hourlyRate, freeAllowanceHours, totalBudget, currency, createdAt
- **ScopeItem** — id, projectId, title, description, isDone, sortOrder (the agreed baseline scope)
- **ChangeRequest** — id, projectId, title, description, requestedBy (client/freelancer), estimatedHours, flatFee (nullable), cost (computed), status (logged/estimated/sent/approved/declined/invoiced), createdAt, decidedAt
- **Approval** — id, changeRequestId, token (signed), decidedBy, decision (approved/declined), note, decidedAt
- **Invoice** — id, projectId, changeRequestId (nullable), amount, currency, stripeInvoiceId, status (draft/sent/paid/void), dueDate, paidAt
- **ActivityLog** — id, projectId, actor, action, metadata (JSON), createdAt (audit trail for everything)

## Seed / initial data

```json
{
  "user": { "name": "Sara Ahmadi", "email": "sara@studio-sara.com", "hourlyRateDefault": 45, "currency": "USD" },
  "projects": [
    {
      "name": "Acme Corp — Marketing Website Redesign",
      "clientName": "Acme Corp", "clientEmail": "pm@acme.example",
      "hourlyRate": 50, "freeAllowanceHours": 2, "totalBudget": 4000,
      "scope": [
        { "title": "Homepage redesign (Figma + build)", "isDone": true },
        { "title": "5 inner pages (About, Pricing, Blog, Contact, Careers)", "isDone": true },
        { "title": "CMS setup for blog posts", "isDone": false },
        { "title": "Basic on-page SEO", "isDone": false }
      ],
      "changes": [
        { "title": "Add live-chat widget", "requestedBy": "client", "estimatedHours": 4, "status": "approved" },
        { "title": "Dark mode for the whole site", "requestedBy": "client", "estimatedHours": 8, "status": "sent" },
        { "title": "Extra homepage hero animation", "requestedBy": "client", "estimatedHours": 2, "status": "logged" },
        { "title": "Migrate blog to new CMS", "requestedBy": "freelancer", "estimatedHours": 6, "status": "declined" }
      ]
    },
    {
      "name": "Bloom Café — Online Ordering",
      "clientName": "Bloom Café", "clientEmail": "owner@bloom.example",
      "hourlyRate": 40, "freeAllowanceHours": 1, "totalBudget": 2500,
      "scope": [
        { "title": "Menu page with photos", "isDone": true },
        { "title": "Checkout with card payments", "isDone": false }
      ],
      "changes": [
        { "title": "Loyalty points system", "requestedBy": "client", "estimatedHours": 10, "status": "estimated" }
      ]
    }
  ]
}
```

## Build roadmap (about 4 weeks)

- **Week 1 — Foundation:** Next.js + Prisma + Postgres scaffold, Clerk auth, workspace/project CRUD, scope checklist UI. Deploy to Vercel with a staging URL.
- **Week 2 — Change log core:** change-request CRUD, pricing engine (hours × rate, free allowance), scope-health dashboard with totals. Seed data from above; unit tests for pricing math.
- **Week 3 — Client approvals:** Resend email sending, signed approval links, tokenized client portal (read-only scope + change list), approve/decline flow with activity log. Playwright E2E for the full loop.
- **Week 4 — Money & polish:** Stripe invoicing for approved changes, PDF export, weekly digest email, templates, landing page, README + demo video. Launch on Product Hunt and X.

## Monetization angle

Free tier covers 2 active projects with unlimited change logging (the hook: freelancers feel the value the first time a client approves a $400 change order). Pro at $12/month unlocks unlimited projects, Stripe invoicing, templates, and the weekly digest. A Team plan at $29/month adds shared workspaces and roles. Because every approved change order is a visible dollar amount ScopeGuard helped recover, the product can honestly market itself as "pays for itself with a single approved change" — and a small 1% fee option on invoices paid through ScopeGuard creates a usage-based revenue line on top of subscriptions.
