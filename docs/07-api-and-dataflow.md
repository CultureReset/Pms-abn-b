# 07 — How a Screen Is Wired to the Database

You asked for less API ceremony and more understanding of *how the display
connects to the back end*. This doc traces that path once, concretely, and then
gives the endpoint surface as a reference table.

---

## 7.1 The path a single number takes

Take the occupancy figure on the Insights overview.

```
 Postgres                packages/api            packages/state         Shell
 ────────                ────────────            ──────────────         ─────
 host_performance_       getPerformance(         usePerformance(        <KpiTile
 snapshots     ─────────▶   {orgId, listingId,  ─▶  scope, range)   ─▶    metric=
 (nightly rollup)           from, to})              └ queryKey:           {occupancy}/>
                            │                         ['perf', scope,
                            │ validated by             range]
                            ▼
                        contracts/performance.ts
                        PerformanceSnapshot (zod)
```

Four rules make this reliable:

1. **The screen never queries.** It calls a hook. The hook owns the query key,
   the cache policy and the refetch triggers.
2. **The response is parsed, not cast.** `contracts` validates at the boundary;
   a schema drift fails loudly in one place instead of rendering `NaN`.
3. **Aggregates are precomputed.** No dashboard screen runs a `GROUP BY` over
   `reservations` at read time — that is what `host_performance_snapshots`
   exists for.
4. **The query key is the identity of the view.** Scope and date range are in
   the key, so switching listings is a cache lookup, not a spinner.

## 7.2 Query key registry

All keys are constructed in one file so invalidation is knowable.

```ts
export const keys = {
  listings:    (scope)            => ['listings', scope],
  listing:     (id)               => ['listing', id],
  calendar:    (listingId, month) => ['calendar', listingId, month],
  reservations:(scope, filters)   => ['reservations', scope, filters],
  reservation: (code)             => ['reservation', code],
  threads:     (scope, folder)    => ['threads', scope, folder],
  thread:      (id)               => ['thread', id],
  performance: (scope, range)     => ['perf', scope, range],
  earnings:    (scope, year)      => ['earnings', scope, year],
  tasks:       (scope, filters)   => ['tasks', scope, filters],
  todayFeed:   (scope)            => ['today', scope],
};
```

## 7.3 What each write invalidates

The cross-section coupling is the part that is easy to get wrong. This table is
the contract.

| Mutation | Invalidates |
|---|---|
| Accept booking request | `reservation`, `reservations`, `calendar`, `todayFeed`, `threads`, `earnings`, `performance` |
| Cancel reservation | same as above, plus `tasks` (auto-tasks cancelled) |
| Edit calendar day(s) | `calendar` (affected months), `listing` (if base price), `todayFeed` |
| Publish / snooze listing | `listing`, `listings`, `calendar`, `performance` |
| Send message | `thread`, `threads`, `todayFeed` (SLA cards) |
| Complete task | `tasks`, `todayFeed` |
| Add payout method | `payoutMethods`, `todayFeed` (clears the verify card) |
| Respond to review | `reviews`, `performance` |

## 7.4 Realtime channels

| Channel | Payload | Effect |
|---|---|---|
| `org:{id}:reservations` | reservation upsert | patch cache, animate the nav badge, toast if new |
| `thread:{id}` | message insert | append to stream, mark delivered |
| `org:{id}:tasks` | task change | patch board/list in place |
| `listing:{id}:calendar` | day change | patch cells (multi-user editing safety) |

Realtime **patches the cache**; it never triggers a blind refetch. A refetch on
every event is what makes dashboards feel unstable.

## 7.5 Endpoint surface (reference)

Grouped by resource. All are authenticated and RLS-scoped; all list endpoints
take `?scope=`, `?cursor=`, `?limit=`.

**Search & public**
`GET /search/listings` · `GET /search/suggest` · `GET /listings/{slug}` ·
`GET /listings/{id}/availability?from&to` · `POST /quotes`

**Reservations**
`POST /reservations` · `GET /reservations` · `GET /reservations/{code}` ·
`POST /reservations/{code}/accept|decline|cancel` ·
`POST /reservations/{code}/alterations` ·
`POST /reservations/{code}/resolutions`

**Listings**
`POST|GET|PATCH /listings[/{id}]` · `POST /listings/{id}/publish|snooze|unlist` ·
`POST /listings/{id}/photos` · `PATCH /listings/{id}/photos/reorder` ·
`PUT /listings/{id}/amenities` · `PUT /listings/{id}/rules` ·
`PUT /listings/{id}/arrival-guide`

**Calendar & pricing**
`GET /listings/{id}/calendar?from&to` ·
`PATCH /listings/{id}/calendar` (bulk day upsert) ·
`PUT /listings/{id}/availability-settings` ·
`GET|POST|DELETE /listings/{id}/pricing-rules` ·
`POST /listings/{id}/ical/import` · `GET /listings/{id}/ical/export`

**Messaging**
`GET /threads` · `GET /threads/{id}` · `POST /threads/{id}/messages` ·
`POST /threads/{id}/read` · CRUD `/templates` · CRUD `/scheduled-messages`

**Money**
`GET /earnings/summary` · `GET /payouts` · `GET /transactions` ·
CRUD `/payout-methods` · `GET /tax-documents`

**Insights**
`GET /insights/overview` · `GET /insights/opportunities` ·
`GET /insights/reviews` · `GET /insights/market`

**Ops & org**
CRUD `/tasks` · CRUD `/task-rules` · `GET|POST /team/members` ·
`GET /permissions` · `GET /notifications` · `PUT /notification-preferences`

**Meta**
`GET /taxonomies/{name}` · `GET /config` · `GET /flags` — these three are what
keep the client free of hard-coded lists.

## 7.6 The server-authority boundary

The client may **display** anything. The client may **decide** almost nothing.
These are computed server-side, always:

- Any price, fee, tax, discount or payout figure (via `quotes`)
- Whether a date range is bookable (min-stay, advance notice, prep time, gaps)
- Whether a reservation may transition state
- Whether a user may perform an action (mirrored in RLS)
- Search ranking and result visibility

A client-side calculation of any of the above may exist only as a clearly
provisional preview that the server response replaces.
