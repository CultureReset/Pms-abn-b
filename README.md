# Pms-abn-b

**What it is.** A specification-only repo for "PMS-ABN", a planned ground-up rebuild of an Airbnb-style short-term-rental platform (guest site, host dashboard, admin back office, cleaner/field app, Android app). It has 15 Markdown documents and one self-contained HTML "system map". There is no application code, no `package.json`, no SQL and no tests.

**What it does.** It describes, screen by screen and table by table, what would be built: architecture and modularity rules, the Postgres data model, every route and click, the API and data flow, a design system, an Android screen catalog and a Google Play release plan.

**Status: placeholder / design docs (no code).** All eight commits are docs by Claude on 2026-08-30. The README says outright that this repo holds "the map, not the machine". GitHub describes it as the map, not the code yet.

## Where it fits

Standalone. It is not part of the Ghost box, Paperclip, approvals or the CyberCheck / GCR stack. If it relates to anything it is the booking and rental side of the wider product line (availability, hosts, reservations), but nothing in the files names A NEXT GENT or reuses its services. It is a vacation-rental platform spec, not a NEXT GENT component.

## How it works

Nothing runs. The docs set out the intended design:

1. **Layers (doc 01).** Two shells (`apps/web` on Next.js, `apps/mobile` on Expo / React Native) sit on a shared core of packages: `contracts` (Zod types), `api`, `domain` (price quoting, availability math, fees, stay validation), `state` (TanStack Query), `modules` (dashboard section registry), `i18n`, `config`, `ui-tokens`. The backend is Postgres on Supabase with row-level security, REST/RPC edge functions, realtime, storage, and workers for payouts, pricing recompute, notifications and iCal sync.
2. **Build rules (README).** No hard-coded content; each dashboard section is a plug-in module; one core, two shells; every screen declares its data needs; the server decides price, availability and permissions.
3. **Data (doc 02).** About 58 tables in groups A to K (identity, property and listing, availability and pricing, search, booking, messaging, money, reviews, operations, platform, relationships). Money is stored as `amount_minor bigint` plus a currency.
4. **Surfaces.** Guest web (doc 03), host dashboard (04), mobile overview (05), routes and click graph (06), API and query keys (07), design system (08), admin back office (09), field app (10), then Android screen catalogs for traveller and host (11, 12), engineering foundation (13) and Play Store release (14).

## What's inside

| Path | What it holds |
| --- | --- |
| `README.md` | Overview, reading order, build rules, link to a published visual map. |
| `docs/01-architecture.md` | Layered architecture and the "nothing hard-coded" contract. |
| `docs/02-data-model.md` | Tables, columns, enums and relationships (sections A to K). |
| `docs/03-public-frontend.md` | Guest pages: home, search, listing detail, checkout, trips, wishlists, messages, account, auth. |
| `docs/04-host-dashboard.md` | Host dashboard sections: Today, Calendar, Listings, Listing editor, Inbox, Insights, Earnings, Reservations, Reviews, Tasks, Teams. |
| `docs/05-mobile-app.md` | Android app overview: Travelling, Hosting and Field modes. |
| `docs/06-navigation-map.md` | All routes and the click graph. |
| `docs/07-api-and-dataflow.md` | Query key registry, invalidation, realtime channels, endpoint list. |
| `docs/08-design-system.md` | Tokens, primitives, domain components, charts, accessibility. |
| `docs/09-admin-backoffice.md` | Operator surface: users, listings, payments, trust and safety, support, config, analytics, audit. |
| `docs/10-field-app.md` | Cleaner / field staff schedule, checklists, offline behaviour. |
| `docs/11-android-catalog-traveller.md`, `docs/12-android-catalog-host.md` | Per-screen specs with IDs (SYS-01 onward, HST-01 onward). |
| `docs/13-android-foundation.md` | Stack, route tree, deep links, offline queue, push, permissions, a11y, security, testing. |
| `docs/14-play-store-release.md` | Signing, tracks, listing, data safety, release checklist. |
| `docs/system-map.html` | Interactive map page (about 72 KB, loads Google Fonts). |

## Run / deploy

Nothing to run or deploy. Open `docs/system-map.html` in a browser, or read the Markdown. The README links to a copy published as a claude.ai artifact. No ports, services or env vars exist. The docs name future stack choices (Supabase, Expo, Sentry, FCM, Maestro), none of which is configured here.

## Last month

Nothing. There are no commits since 2026-11-07. The full history is eight commits on 2026-08-30 (all "docs:"), in this order: architecture, data model and public front end; host dashboard, mobile app, navigation, data flow and design system; the interactive system map; admin and field surfaces; the Android traveller and host catalogs; Android foundation and Play Store release; an index update; and a system-map extension. A second branch, `claude/repo-code-analysis-y4n1k7`, exists but I did not read it. The default branch is `claude/airbnb-dashboard-friending-redesign-qdmrds`.

## Gaps and risks

- No code at all. Everything is a plan, so nothing in it is tested against a real build.
- The default branch has an auto-generated name, and the repo name does not say what it is.
- Not linked to the rest of the product line. It may be an unrelated side project.
- No secrets found. The docs contain no keys or credentials.
