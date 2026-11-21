# MenuBoard — QR Digital Menus for Cafés & Restaurants

**One-line pitch:** MenuBoard lets any café or restaurant build a beautiful, always-up-to-date digital menu in minutes and share it with customers through a single QR code — no app install, no reprinting.

## Problem & target users

Small cafés and restaurants still print paper menus. Every price change, seasonal dish, or sold-out item means reprinting — slow, wasteful, and expensive. Customers increasingly expect to scan a QR code, browse photos, and see live availability before ordering.

**Target users:**
- Independent cafés, restaurants, food trucks, and juice bars (1–5 branches)
- Small hotel and catering businesses that rotate menus seasonally
- Their customers, who want a fast, readable, photo-rich menu on their own phone — in Persian or English

## Tech stack

- **Next.js 15 (App Router) + TypeScript** — one codebase for the marketing site, the owner dashboard, and the public menu pages, with server-side rendering for fast menu loads on weak mobile connections.
- **Tailwind CSS + shadcn/ui** — rapid, consistent UI work; the public menu must look like a designed product, not a spreadsheet.
- **PostgreSQL (Supabase)** — relational data fits menus perfectly (venues → categories → items → options); Supabase adds auth and file storage in one place.
- **Supabase Storage** — dish photos uploaded by owners, served through a CDN with automatic resizing.
- **Vercel** — zero-config hosting with preview deployments for every change; edge caching keeps public menu pages fast worldwide.
- **Resend** — transactional email (welcome, weekly view digest, price-change reminders) without running a mail server.
- **Stripe** — subscriptions and one-off payments; the free tier is the acquisition funnel.

## Architecture overview

Three surfaces share one backend:

1. **Public menu (`/{venue-slug}`)** — a server-rendered, mobile-first page. Menu data is cached at the edge and revalidated whenever the owner saves a change, so a price edit is live in under a second. No JavaScript framework is required to view a menu; photos lazy-load.
2. **Owner dashboard (`/dashboard`)** — authenticated with Supabase Auth (email magic link). Owners manage venues, categories, items, photos, and themes, and see simple analytics (scans per day, most-viewed dishes).
3. **QR & print service** — a serverless function renders a print-ready QR card (PDF) with the venue logo and short URL; the owner prints it once and places it on tables.

Data flow: owner edits in the dashboard → API route validates and writes to Postgres → cache revalidation triggers for that venue's public page → the QR link never changes, so printed codes keep working forever.

## MVP feature list (prioritized)

**P0 — must ship:**
1. Owner signup and venue creation (name, logo, address, contact)
2. Menu builder: categories, items (name, description, price, photo, tags like vegetarian/spicy), drag-to-reorder
3. Public menu page at `menuboard.app/{venue-slug}` — fast, mobile-first, RTL + Persian/English support
4. QR code generation + printable table card (PDF)
5. Instant publish: edits go live immediately, QR link never changes

**P1 — right after launch:**
6. Availability toggle per item ("sold out today") with one tap
7. Multi-language toggle on the public menu (Persian ⇄ English)
8. Basic analytics: scans per day, top-viewed dishes
9. Theme presets (dark café, minimal, warm bistro) + custom accent color

**P2 — polish:**
10. Combo/meal-deal builder and daily-special banner
11. Customer feedback (star rating per dish) and a weekly digest email to the owner
12. Multi-branch support under one account

## Data model

- **User** — id, email, name, plan (free/pro), created_at
- **Venue** — id, user_id, slug (unique), name, logo_url, address, phone, currency, default_language, theme (preset + accent color), is_published
- **Category** — id, venue_id, title, title_fa, sort_order, is_visible
- **MenuItem** — id, category_id, name, name_fa, description, description_fa, price (integer, minor units), photo_url, tags (array: vegetarian, vegan, spicy, popular), is_available, sort_order
- **ItemOption** — id, menu_item_id, label (e.g. "Small / Large"), price_delta
- **MenuView** — id, venue_id, menu_item_id (nullable), viewed_at, user_agent, country — append-only analytics log
- **Subscription** — id, user_id, stripe_customer_id, stripe_subscription_id, status, current_period_end

## Seed / initial data (concrete sample records)

Venue: **Café Aftab** — slug `cafe-aftab`, Tehran, currency IRR, languages fa/en, theme "warm bistro", accent `#C2703D`.

Categories:
- صبحانه (Breakfast) — sort 1
- نوشیدنی‌های گرم (Hot Drinks) — sort 2
- دسر (Desserts) — sort 3

Items:
- صبحانه ایرانی (Persian Breakfast) — 285,000 IRR — "نان سنگک، پنیر، گردو، سبزی، چای" — tags: popular — photo: `seed/breakfast-01.jpg`
- املت قارچ (Mushroom Omelette) — 240,000 IRR — tags: vegetarian
- قهوه ترک (Turkish Coffee) — 95,000 IRR — options: Small +0 / Large +30,000
- لاته (Caffè Latte) — 120,000 IRR — options: Small +0 / Large +35,000
- چیزکیک زعفرانی (Saffron Cheesecake) — 180,000 IRR — tags: popular
- بستنی سنتی (Traditional Ice Cream) — 110,000 IRR

## Build roadmap (week-by-week, ~4 weeks)

- **Week 1 — Foundation:** Next.js + Supabase project, auth (magic link), venue CRUD, database schema and storage buckets. End of week: an owner can sign up and create a venue.
- **Week 2 — Menu builder:** category/item CRUD with drag-to-reorder, photo upload with resizing, availability toggle, RTL Persian/English fields. End of week: a complete menu can be built in the dashboard.
- **Week 3 — Public menu + QR:** server-rendered public menu page, edge caching + revalidation, theme presets, QR generation and printable PDF card. End of week: a real café can print its QR and serve customers.
- **Week 4 — Payments & polish:** Stripe subscription (free 1 venue / Pro unlimited + analytics), analytics dashboard, weekly digest email, landing page, and a beta launch with 3–5 real cafés.

## Monetization angle

Freemium. Free plan: one venue, up to 30 items, MenuBoard branding on the menu footer. Pro at $9/month (or 350,000 IRR/month for local payment): unlimited venues and items, no branding, analytics, custom theme colors, and multi-language menus. The wedge is the reprint cost: a café that reprints menus twice a year already spends more than a year of Pro, and the QR card is printed once and never expires — so the pitch is not "a nicer menu", it is "stop paying to reprint menus".
