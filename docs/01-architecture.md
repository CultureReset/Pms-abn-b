# 01 — Architecture & The Modularity Contract

## 1. The shape of the system

```
┌──────────────────────────────────────────────────────────────────┐
│  SHELLS  (view layer only — the only per-platform code)          │
│                                                                  │
│   apps/web        Next.js — guest site + host dashboard          │
│   apps/mobile     Expo / React Native — Android (iOS later)      │
└────────────────────────────┬─────────────────────────────────────┘
                             │  imports, never reaches around
┌────────────────────────────▼─────────────────────────────────────┐
│  CORE  (100% shared, zero platform imports, zero JSX)            │
│                                                                  │
│   packages/contracts   Zod schemas + TS types. Single source of  │
│                        truth for every entity and payload.       │
│   packages/api         Typed client. One function per endpoint.  │
│   packages/domain      Pure business logic: price quoting,       │
│                        availability math, fee breakdown, stay    │
│                        validation, status transitions.           │
│   packages/state       Server-cache + mutations (TanStack Query) │
│                        and the query-key registry.               │
│   packages/modules     The dashboard section registry.           │
│   packages/i18n        Every user-visible string.                │
│   packages/config      Runtime config: fees, currencies, flags.  │
│   packages/ui-tokens   Design tokens as data (see doc 08).       │
└────────────────────────────┬─────────────────────────────────────┘
                             │  HTTP / WS
┌────────────────────────────▼─────────────────────────────────────┐
│  BACKEND                                                         │
│   Postgres (Supabase) + Row Level Security                       │
│   REST/RPC edge functions   ·   Realtime channels   ·   Storage  │
│   Workers: payouts, pricing recompute, notifications, iCal sync  │
└──────────────────────────────────────────────────────────────────┘
```

**The rule that makes this work:** a shell may only talk to core. Core may only
talk to backend. A screen in `apps/mobile` and the equivalent screen in
`apps/web` call the *same* hook from `packages/state`, get the *same* typed
object from `packages/contracts`, and differ only in how they lay it out.

## 2. What "nothing hard-coded" actually means

This is the requirement that most rebuilds fail. Concretely, five things move
out of code and into data:

### 2.1 Content and labels → `packages/i18n`

Never:
```tsx
<button>Save changes</button>
<h2>Your listings</h2>
```
Always:
```tsx
<Button>{t('listing.editor.save')}</Button>
<Heading>{t('listings.index.title')}</Heading>
```
Every string in this spec that appears in quotes is a **key**, not a literal.

### 2.2 Taxonomies → database tables

Amenities, property types, room types, cancellation policies, house-rule types,
languages, currencies, review categories, tag lists, rejection reasons — every
one of these is a row, not an enum in a `.ts` file. A new amenity is an INSERT,
not a deploy. See `taxonomy_*` tables in doc 02.

### 2.3 Money → `packages/config` + server recompute

No fee percentage, minimum price, service-fee rate, tax rate or currency
rounding rule appears in a component. The client *displays* a quote it was
given; it never *computes* one it can act on. (It may compute an optimistic
preview, clearly marked, that the server overwrites.)

### 2.4 Navigation and sections → the module registry

The dashboard shell renders whatever the registry gives it. It contains no list
of sections. Removing "Insights" is deleting one module file.

### 2.5 Behaviour that varies → feature flags & policy objects

Instant Book, Smart Pricing, team permissions, channel sync, tax collection —
each is a capability the tenant may or may not have. Screens read capability,
they do not assume it.

## 3. The module contract

Every dashboard section — Today, Calendar, Listings, Inbox, Insights, Earnings,
Reviews, Tasks, Teams, Settings, and any future section — is a module
implementing exactly this interface. Nothing else may be added to the shell.

```ts
// packages/modules/types.ts
export interface DashboardModule {
  /** Stable identifier. Used in routes, permissions, analytics, and as the
   *  i18n namespace root. Never displayed. */
  id: string;

  /** i18n keys — never literal text. */
  titleKey: string;
  descriptionKey?: string;

  /** Where it appears in the shell. */
  placement: {
    primaryNav?: { order: number };          // web header / mobile tab bar
    overflowMenu?: { group: string; order: number };
    mobileTab?: { order: number; icon: IconName };
  };

  /** Who may see it at all. Evaluated before the route is registered, so an
   *  unauthorised module is not merely hidden — it does not exist. */
  visibility: {
    roles: Role[];                    // owner | manager | co_host | cleaner | admin
    capabilities?: Capability[];      // e.g. 'pricing.smart', 'channels.sync'
    flag?: string;                    // feature flag key
    predicate?: (ctx: HostContext) => boolean;  // e.g. hide until 1st listing
  };

  /** Routes this module owns. The shell mounts these; it does not know them. */
  routes: ModuleRoute[];

  /** Badge shown on nav (unread count, action-required count). Polled or
   *  pushed via realtime. Returning 0 hides the badge. */
  badge?: (ctx: HostContext) => Promise<{ count: number; tone: 'info'|'urgent' }>;

  /** Cards this module can contribute to the Today screen. This is how Today
   *  stays generic: it renders contributions, it does not import sections. */
  todayCards?: TodayCardProvider[];

  /** Search entries this module exposes to global command search. */
  searchProviders?: SearchProvider[];

  /** Data the module needs prefetched before first paint. */
  prefetch?: (ctx: HostContext) => QueryKey[];
}
```

Registration is a single call, and the shell reads only the registry:

```ts
// packages/modules/registry.ts
register(todayModule);
register(calendarModule);
register(listingsModule);
// ... adding a section is one line + one folder
```

### Why Today is a registry consumer, not a special case

The natural mistake is to build the Today screen as a hand-written stack of
widgets that imports from Calendar, Inbox and Earnings. That single decision
un-modularises the whole dashboard. Instead, Today renders
`registry.collectTodayCards(ctx)` — each module contributes its own cards, with
a priority and a tone, and Today sorts and lays them out without knowing what
any of them are.

## 4. Roles and permissions

Permissions are data (`role_permissions` table), evaluated in one place, and
enforced twice: in the UI (to hide impossible actions) and in RLS (to make them
actually impossible).

| Role | Scope |
|------|-------|
| `owner` | Everything on their own properties, including payouts and legal |
| `manager` | Everything operational; no payout-method or tax changes |
| `co_host` | Per-listing grant: calendar, messages, reservations |
| `cleaner` | Tasks and schedule for assigned listings only; no financials |
| `admin` | Platform back-office; separate surface, audited |

A `co_host` grant is per listing, so permission checks are always
`can(user, action, resource)` — never `user.role === 'owner'`.

## 5. Multi-property from day one

The single most expensive retrofit in this domain is assuming one host owns one
listing. The data model and every screen assume **N listings grouped into
portfolios**, and every list, calendar and report has a listing scope selector
whose value lives in URL state (so views are shareable and back works).

Scope resolution order: URL param → last used (persisted) → all listings.
