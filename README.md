# Pms-abn-b

Specification documents (no code) for an Airbnb-style vacation-rental platform: guest site, host dashboard, admin back office, cleaner app and an Android app.

## What it is

A blueprint. The repo holds 16 files, all documentation, written so that a later build is "mechanical rather than improvised". A guest searches, books and manages a trip; a host manages listings, calendar, price, reservations and payouts; a field worker (cleaner) turns properties over; an operator moderates, refunds and configures the whole thing. There is no `package.json`, source code, SQL or script in the repo.

## How it works

Read the docs in `docs/` in order:

- `01-architecture.md`: proposed layers. Next.js web app, an Expo / React Native Android app, shared packages (contracts, api, domain, state, modules, i18n, config, ui-tokens), Postgres on Supabase with row-level security, edge functions, realtime, storage.
- `02-data-model.md`: every table, column, enum and relationship, as a written spec (not a migration).
- `03-public-frontend.md`, `04-host-dashboard.md`, `09-admin-backoffice.md`, `10-field-app.md`: the screens for guest, host, admin and field staff.
- `05-mobile-app.md`, `11-android-catalog-traveller.md`, `12-android-catalog-host.md`, `13-android-foundation.md`, `14-play-store-release.md`: the Android app and its release.
- `06-navigation-map.md`, `07-api-and-dataflow.md`, `08-design-system.md`: routes, data flow, design tokens.
- `system-map.html`: a single-file interactive version of the spec.

Build rules the docs set out: no hard-coded content, every dashboard section is a plug-in module, one shared core with two shells, every screen declares its data needs, and the server is the authority on price, availability and permissions.

## Run it

Nothing to run or install. Open `docs/system-map.html` in a browser, or read the markdown files. No environment variables are used.

## Status

Stalled: detailed specification only; no application code was ever written.

## Where it fits

```mermaid
flowchart LR
  SPEC[Pms-abn-b docs] -.->|would be built into| WEB[Next.js web app]
  SPEC -.-> AND[Expo Android app]
  WEB -.-> SB[(Supabase Postgres)]
  AND -.-> SB
```

Dashed lines mean planned, not built. Nothing in this repo calls or is called by another repo.

## Related repos

- Boat-booker: same "rebuild a marketplace in a modular way" approach, but it actually implements a booking marketplace (for boat trips), so it could serve as a starting point.
- launching-GCR (`rental-profile.html`) and cybercheck-api-database: touch rentals only by topic; no shared code.
