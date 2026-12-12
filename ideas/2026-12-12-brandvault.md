# BrandVault — One living link for every brand asset a small team actually uses

**One-line pitch:** BrandVault gives freelancers and small studios a single, always-current brand kit — logos, colors, fonts, and usage rules — that clients and collaborators can open, copy, and download without ever asking "which file is the final one?"

## Problem & target users

Brand assets rot in chat threads. A designer delivers a logo pack, and three months later the client is using a stretched PNG from an old email, the wrong blue, and a font nobody licensed. The source of truth exists — usually in the designer's Figma file or a Drive folder — but it is not reachable by the people who need it at the moment they need it: a social-media manager making a post, a printer asking for CMYK values, a new hire building a slide deck.

Existing tools split the problem badly. Full digital-asset managers are priced and complex for enterprises. Static brand-guideline PDFs are out of date the week they are exported. Shared folders have no notion of "approved" vs. "draft", no copy-to-clipboard color values, and no version history a non-designer can understand.

**Target users:**

- **Freelance brand designers** who want a professional handoff artifact that makes their work look maintained, not abandoned.
- **Small studios and agencies (2–20 people)** juggling 5–50 client brands, each with its own assets and rules.
- **Founders and marketing generalists** at small companies who are the accidental brand managers and need one link to send anyone who asks.

The wedge is the handoff moment: the day a designer delivers a brand, BrandVault becomes the link that replaces the ZIP file.

## Tech stack

- **Next.js (App Router) + TypeScript** — one codebase for the marketing site, the authenticated app, and the public brand-kit pages, with server rendering so public kits load fast and index well.
- **PostgreSQL (via Neon or Supabase)** — brands, assets, and versions are deeply relational; a real database keeps permissions and history honest.
- **Prisma** — type-safe queries and migrations a solo developer can reason about without hand-writing SQL for every screen.
- **Tailwind CSS + shadcn/ui** — a design tool must itself look designed; a component system keeps the UI consistent while shipping fast.
- **Cloudflare R2 (S3-compatible object storage)** — logo files are write-once, read-many; R2's zero egress fees make public download links cheap at any scale.
- **Clerk or Auth.js** — email + Google sign-in and organization support without building auth from scratch; organizations map directly to studios.
- **Resend** — transactional email for invites, share-link notifications, and weekly digest of kit activity.
- **Vercel** — zero-ops deployment for the Next.js app, with preview deployments per pull request.
- **Sharp (server-side image processing)** — generates PNG/WebP renditions and thumbnails from uploaded SVG/PNG masters on upload.

## Architecture overview

BrandVault is a modular monolith: one Next.js application, one Postgres database, one object-storage bucket. No microservices — a solo developer's scarcest resource is operational attention.

Three surfaces share the codebase:

1. **Studio app (authenticated):** designers manage brands, upload assets, set colors and typography, write usage rules, and control sharing. All writes go through server actions / route handlers that check organization membership before touching data.
2. **Public brand kit (unauthenticated, share-token gated):** a read-only, server-rendered page at `brandvault.app/k/<slug>` (or a custom domain on paid plans). It renders the current approved version of every asset, with copy-to-clipboard values and one-click downloads. Public pages are cached at the edge and invalidated when a new version is published.
3. **Asset delivery:** files live in R2 under content-addressed keys (`<brand_id>/<asset_id>/<version>/<hash>.<ext>`). Downloads are served through short-lived signed URLs or a CDN domain, so a kit link can be shared publicly without exposing the whole bucket.

The core design decision is **versioning at the asset level, publishing at the kit level**. Uploading a new logo creates a draft version; nothing changes publicly until the designer clicks "Publish kit", which snapshots the approved version of every asset into a `KitRelease`. That gives clients stability ("the link never changes under us") and designers freedom to iterate in private. Every release is immutable and diffable: the history view shows exactly which logo, color, or rule changed between releases.

Background work (thumbnail generation, format conversion, zip-pack assembly for "download all") runs as queued jobs triggered on upload, keeping request handlers fast. A full-kit ZIP is generated per release and cached, so "download everything" is a single static file fetch.

## MVP feature list (prioritized)

**P0 — the handoff loop (must ship):**

1. Sign up, create a workspace (organization), invite teammates by email.
2. Create a brand: name, slug, short description, primary logo.
3. Upload logo assets (SVG, PNG, PDF, EPS) with variant tags: primary / secondary / icon / wordmark, light / dark / mono.
4. Define the color palette: name, HEX, RGB, CMYK, and Pantone (manual entry), each with one-click copy in every format.
5. Define typography: font name, role (display / body / mono), weights, and a link to where to license or download it.
6. Usage rules: short do/don't entries with optional example images (clear space, minimum size, backgrounds to avoid).
7. Publish a kit release; get a public share link with optional password and expiry.
8. Public kit page: browse assets, copy colors, download individual files or the full ZIP pack.
9. Version history: every publish creates a release; view what changed and roll back.

**P1 — retention and polish:**

10. Asset request flow: a client viewing a kit can request a missing format; the designer gets an email and can fulfill it in two clicks.
11. View/download analytics per kit (who opened it, what they downloaded) — the feature that makes designers keep the link alive.
12. Custom domains and removal of BrandVault branding on paid plans.
13. Auto-generated favicon / social-avatar pack from the icon variant.
14. Figma import: pull colors and exported assets from a Figma file instead of uploading by hand.

**Explicitly out of scope for the MVP:** a logo editor, AI generation of any kind, print-shop ordering, and enterprise SSO. The product is a vault and a link, not a design tool.

## Data model (key entities and their fields)

- **Workspace** — `id`, `name`, `slug`, `plan` (free / studio / agency), `created_at`. Owns brands and members.
- **Member** — `id`, `workspace_id`, `user_id`, `role` (owner / editor / viewer), `invited_at`, `joined_at`.
- **Brand** — `id`, `workspace_id`, `name`, `slug`, `description`, `website_url`, `status` (draft / published / archived), `created_at`, `updated_at`.
- **Asset** — `id`, `brand_id`, `kind` (logo / icon / pattern / photo / document), `variant` (primary / secondary / mono), `background` (light / dark / any), `display_name`, `sort_order`.
- **AssetVersion** — `id`, `asset_id`, `version_number`, `storage_key`, `file_format`, `file_size_bytes`, `width_px`, `height_px`, `checksum`, `uploaded_by`, `created_at`, `is_approved`.
- **Color** — `id`, `brand_id`, `name`, `hex`, `rgb`, `cmyk`, `pantone`, `role` (primary / secondary / accent / neutral), `sort_order`.
- **Typeface** — `id`, `brand_id`, `family_name`, `role` (display / body / mono), `weights` (array), `license_url`, `notes`.
- **UsageRule** — `id`, `brand_id`, `title`, `body`, `polarity` (do / dont), `example_asset_version_id` (nullable), `sort_order`.
- **KitRelease** — `id`, `brand_id`, `release_number`, `published_by`, `published_at`, `changelog_note`, `zip_storage_key`, `snapshot` (JSON of approved asset-version ids, colors, typefaces, rules at publish time).
- **ShareLink** — `id`, `brand_id`, `token`, `password_hash` (nullable), `expires_at` (nullable), `allow_downloads` (bool), `created_by`, `revoked_at` (nullable).
- **KitEvent** — `id`, `brand_id`, `share_link_id` (nullable), `event_type` (view / download / copy_color / request), `asset_id` (nullable), `referrer`, `created_at`. Powers the analytics view; no personal data beyond an optional requester email.

## Seed / initial data (concrete sample records)

A demo workspace ships with one fully built fictional brand so a new user sees the end state before uploading anything:

- **Workspace:** "Northwind Studio", plan `studio`, owner member with role `owner`.
- **Brand:** "Kaffa Roasters", slug `kaffa-roasters`, description "Specialty coffee roastery — wholesale and two cafés.", status `published`.
- **Assets:**
  - Logo, primary, light background — `kaffa-logo-primary.svg` (plus PNG and PDF renditions), approved version 3.
  - Logo, primary, dark background — `kaffa-logo-primary-dark.svg`, approved version 2.
  - Icon, any background — `kaffa-bean-mark.svg`, approved version 4.
  - Pattern — `kaffa-topography-pattern.png`, approved version 1.
- **Colors:**
  - "Espresso" — `#2B1D16`, RGB 43/29/22, CMYK 0/32/49/83, role `primary`.
  - "Crema" — `#E8DCC8`, RGB 232/220/200, CMYK 0/5/14/9, role `secondary`.
  - "Ember" — `#C4552A`, RGB 196/85/42, CMYK 0/57/79/23, role `accent`.
  - "Steam" — `#F7F3EC`, RGB 247/243/236, CMYK 0/2/4/3, role `neutral`.
- **Typefaces:** "Fraunces" (display, weights 400/600/900, license link to Google Fonts); "Inter" (body, weights 400/500/600).
- **Usage rules:** Do — "Keep clear space equal to the height of the bean mark on all sides." Don't — "Never place the primary logo on Ember; use the dark-background variant instead." Don't — "Do not stretch, outline, or recolor the wordmark."
- **KitRelease:** release 3, changelog "Updated bean mark to v4; added Ember as accent color.", published with a generated ZIP pack.
- **ShareLink:** token `kaffa-demo`, downloads allowed, no password, no expiry.

A second seed brand in `draft` status ("Fjord & Fern", a plant shop, two assets, no release yet) shows the unpublished state and the publish checklist.

## Build roadmap (week-by-week, ~4 weeks)

**Week 1 — Skeleton and asset pipeline.** Next.js app with auth and workspaces; brand CRUD; file upload to R2 with Sharp-generated thumbnails and PNG renditions; asset list with variant/background tagging. Exit criteria: a designer can sign up, create a brand, and upload a logo pack that renders correctly in the studio app.

**Week 2 — The kit itself.** Colors, typefaces, and usage rules editors; the publish flow that snapshots a `KitRelease`; the public kit page with copy-to-clipboard values, per-file downloads, and the generated full-kit ZIP. Exit criteria: the Kaffa Roasters seed kit is reachable at a public link and a stranger can download the right logo in under 30 seconds.

**Week 3 — Sharing, safety, and history.** Share links with password/expiry/revocation; release history with diffs and rollback; permission checks audited on every route; empty states, onboarding checklist, and the seeded demo workspace. Exit criteria: a second user can be invited as a viewer and cannot edit; a revoked link 404s immediately.

**Week 4 — Launch readiness.** Kit analytics (views/downloads), asset-request flow, billing via Stripe (free vs. studio plan limits: brands, members, custom domain), landing page with a live demo kit embedded, error tracking, and a soft launch to 10 designer friends for feedback. Exit criteria: a stranger can sign up, publish a kit, and pay — end to end, without help.

## Monetization angle

BrandVault charges the designer, not the client: a free tier (1 brand, public link with BrandVault branding) makes the handoff link a habit, and a Studio plan (~$12/month) unlocks unlimited brands, password-protected links, analytics, and custom domains — priced below one hour of billable design time, which is exactly the time it saves every month answering "can you resend the logo?" Agencies pay a higher tier per workspace for member seats and white-label kits. The public kit page is also the growth engine: every client, printer, and collaborator who opens a kit sees a polished page with a quiet "Made with BrandVault" footer, turning each handoff into distribution to precisely the people who manage brands.
