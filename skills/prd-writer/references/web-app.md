# Web Application PRD Template

Use when the product is a browser-rendered application — typically combining a frontend (SPA or server-rendered), a backend, a database, and authentication. SaaS products almost always fit here.

This file shows what concrete, specific content looks like for a web app — it is not a structural rewrite of SKILL.md.

---

## Common features to consider

Surface these in the Phase 2 interview so the user can confirm in/out of scope:

- **Authentication** — email/password, magic link, OAuth (Google, GitHub, Microsoft), SSO/SAML for B2B
- **Account / organization model** — single-user, multi-user team, multi-tenant org-scoped
- **Roles & permissions** — owner/admin/member/guest; per-resource permissions if relevant
- **Onboarding flow** — first login, empty states, sample data, product tour
- **Billing & subscriptions** — Stripe integration, plans, usage-based, trial period
- **Email notifications** — transactional (auth, billing, mentions) and digest (daily/weekly summary)
- **In-app notifications** — notification center, unread badge, mark-as-read
- **Search** — global search across resources, scoped search within a view
- **Settings** — personal profile, org settings, integrations, billing
- **Audit log** — who did what, when (often required for B2B or compliance)
- **API access** — public REST/GraphQL API, personal access tokens, webhooks
- **Mobile responsiveness** — phone-friendly layouts vs separate mobile app
- **Accessibility** — WCAG 2.1 AA conformance level

---

## What "specific" looks like — web app capabilities

> Bad: "Users can upload files."

> Good: "Users drag-and-drop files into the upload zone or click to browse. Up to 25 files per batch, 100 MB each, total batch size up to 1 GB. Accepted formats: PDF, DOCX, XLSX, PNG, JPG, MP4. Files are stored in S3 with server-side encryption and a 7-year retention policy. Upload progress shows per-file percentage, total elapsed time, and estimated time remaining. Failed uploads can be retried individually without re-uploading the whole batch."

> Bad: "Dashboard with metrics."

> Good: "Dashboard shows 6 KPI cards (total revenue, new signups, active users, conversion rate, churn, MRR) for the selected date range. Default range is last 30 days. User can change to last 7d, 30d, 90d, YTD, or custom. Each card shows the absolute value, percent change vs previous period, and a 30-day sparkline. Cards refresh every 5 minutes via background polling; manual refresh button in the header forces immediate reload."

Always specify:
- Page-load latency targets (e.g., FCP < 1.5s, TTI < 3s)
- API response time targets (e.g., reads < 200ms p95, writes < 500ms p95)
- Browser support (e.g., latest 2 versions of Chrome, Safari, Firefox, Edge)
- Concurrent user / session limits per account if relevant
- Pagination defaults (page size, max page size)
- Real-time vs polling vs manual refresh for data displays

---

## Common Foundation features for web apps

Almost always Foundation in Section 8 Part 2:

- **Project scaffolding & layout** — framework setup (Next.js/Remix/Rails/Django), top-level routing, base layout shell, global styles
- **Authentication system** — db schema for users/sessions, session middleware, login/signup/logout flows, password reset
- **Database & ORM setup** — connection config, migration system, base entity conventions

Sometimes Foundation, depending on whether they enable later features:

- **Org/tenant model** — if the entire app is multi-tenant, the tenant scoping middleware is Foundation
- **Notification infrastructure** — if many features depend on sending email/in-app notifications, the dispatcher is Foundation
- **File storage** — if many features upload/store files, the storage abstraction is Foundation

NOT Foundation (these are domain features):
- Dashboard pages (even when they create new route subtrees)
- Specific CRUD screens
- Integrations with third-party services for one specific feature

---

## Error Handling — common web app scenarios

Draft scenarios for these when the feature qualifies:

- **Session expired mid-action** — preserve form state, redirect to login, return to original page after re-auth
- **Network failure during save** — autosave drafts, show "saving failed, retry" indicator, never silently lose user input
- **Concurrent edit conflict** — detect via updated_at or version field; show "this was changed by X, reload or overwrite?" dialog
- **Payment declined** — clear message with reason (insufficient funds, card expired), retry option, contact support link
- **File upload too large / wrong format** — reject client-side before upload starts, show specific limit
- **Rate limit exceeded** — show how long until reset, no destructive retry
- **Permission denied** — generic "you don't have access" for security-sensitive cases; informative for collaboration cases (e.g., "ask the owner to invite you")

---

## Cross-Feature Integration — web app examples

- "Logging in via F01 sets the session that all subsequent feature requests (F02-FNN) authenticate against"
- "Uploading a file via F03 makes it immediately available in the document list view F04 without page reload"
- "Updating a user's display name via F02 reflects in comment author tags across F05, F06, F07 within 5 seconds"
- "Deleting a project via F08 cascades to remove its members from the team view F09 and revokes their access to F10"
- "Marking a notification as read in F11 updates the unread badge in the global header F01 in real time"
