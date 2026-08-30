# PMS-ABN — Airbnb-Class Rental Platform, Rebuilt Modular

A ground-up rebuild of an Airbnb-style short-term-rental platform: the **public
guest front end** and the **host / property-manager dashboard**, shipped to
**web** and **Android (Expo / React Native)** from one shared core.

This repository currently contains **the map, not the machine**. Before writing
application code, every screen, every section, every button, every field and
every table is specified here so the build is mechanical rather than
improvised.

## Read the map in this order

| Doc | What it answers |
|-----|-----------------|
| [`docs/01-architecture.md`](docs/01-architecture.md) | How the system is layered, and what "modular, nothing hard-coded" concretely means |
| [`docs/02-data-model.md`](docs/02-data-model.md) | Every table, column, enum and relationship behind every screen |
| [`docs/03-public-frontend.md`](docs/03-public-frontend.md) | The guest side: home, search, listing page, booking flow, trips |
| [`docs/04-host-dashboard.md`](docs/04-host-dashboard.md) | The host dashboard, section by section, control by control |
| [`docs/05-mobile-app.md`](docs/05-mobile-app.md) | The Android app in overview: modes, tabs, what changes from web and why |
| [`docs/06-navigation-map.md`](docs/06-navigation-map.md) | Every route, and where every click goes, on both platforms |
| [`docs/07-api-and-dataflow.md`](docs/07-api-and-dataflow.md) | How a pixel on screen is wired to a row in the database |
| [`docs/08-design-system.md`](docs/08-design-system.md) | Tokens, primitives and the component vocabulary both platforms share |
| [`docs/09-admin-backoffice.md`](docs/09-admin-backoffice.md) | The operator surface: moderation, finance, trust & safety, taxonomy, flags, audit |
| [`docs/10-field-app.md`](docs/10-field-app.md) | The cleaner / field-staff mode: schedule, checklists, offline contract |

### The Android app, in full

| Doc | What it answers |
|-----|-----------------|
| [`docs/11-android-catalog-traveller.md`](docs/11-android-catalog-traveller.md) | Every system, auth and traveller screen — app bar, body, every control, gestures, states, exits |
| [`docs/12-android-catalog-host.md`](docs/12-android-catalog-host.md) | Every hosting screen, same depth |
| [`docs/13-android-foundation.md`](docs/13-android-foundation.md) | Stack, route tree, deep links, offline queue, push channels, permissions, theming, a11y, performance budget, security, testing |
| [`docs/14-play-store-release.md`](docs/14-play-store-release.md) | Signing, tracks, staged rollout, store listing, data safety, policy compliance, release checklist |

## The one-paragraph version

A **guest** searches listings, opens a listing, books it, and manages the trip.
A **host** owns listings, controls their availability and price on a calendar,
receives reservations, talks to guests, gets paid, and is measured on
performance. A **field worker** turns the property over between the two. An
**operator** moderates, refunds and configures the whole thing. Everything else
in the product is a refinement of those sentences. The dashboard is simply the
host's control surface over the state that guest actions keep changing.

**Four surfaces, five modes:** guest web · host web · admin web · and one
Android app carrying Travelling, Hosting and Field modes — all on one shared
core.

## Non-negotiable build rules

1. **No hard-coded content.** No literal strings, prices, fees, amenity lists,
   statuses, or nav items in components. All of it is data or config.
2. **Every dashboard section is a plug-in module** implementing one contract.
   Adding a section must never require editing the shell.
3. **One core, two shells.** Types, state, validation, permissions and the API
   client are shared. Only the view layer is per-platform.
4. **Every screen declares its data needs.** No component fetches ad hoc.
5. **Server is the authority.** Price, availability and permissions are
   recomputed server-side. The client never decides money.

## Visual map

An interactive, browsable version of this spec — the guest→host loop, the
filterable screen inventory with web/Android deltas, calendar states, and the
build order — is published at:

https://claude.ai/code/artifact/29bb0677-0e37-4a6c-adf0-e7e3796b8c5d

Source: [`docs/system-map.html`](docs/system-map.html)
