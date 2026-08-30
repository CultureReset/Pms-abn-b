# 06 — Navigation Map: Every Route, Every Click

Web routes and Expo routes are kept **identical by convention** so one deep
link works everywhere.

---

## 6.1 Public routes

| Route | Screen | Primary exits |
|---|---|---|
| `/` | Home / explore | card → `/rooms/[slug]`, search → `/s/[loc]`, category → `/?category=` |
| `/s/[location]` | Search results | card → `/rooms/[slug]`, filters → modal, map toggle |
| `/rooms/[slug]` | Listing detail | `Reserve` → `/book/stays/[id]`, host → `/users/[id]`, reviews → modal |
| `/book/stays/[id]` | Checkout | success → `/trips/[code]`, edit → back to listing |
| `/trips` | Trips index | card → `/trips/[code]` |
| `/trips/[code]` | Trip detail | message → `/messages/[thread]`, change → alteration, review → `/reviews/new` |
| `/wishlists` · `/wishlists/[id]` | Wishlists | item → `/rooms/[slug]` |
| `/messages` · `/messages/[thread]` | Guest inbox | context → `/trips/[code]` |
| `/users/[id]` | Public profile | listing → `/rooms/[slug]` |
| `/account-settings/*` | Account | row → sub-page |
| `/help` | Help centre | article, contact |

## 6.2 Host routes

| Route | Screen | Primary exits |
|---|---|---|
| `/hosting` | Today | every card deep-links into its owning module |
| `/hosting/inbox` · `/hosting/inbox/[thread]` | Inbox | → reservation, listing, guest |
| `/hosting/inbox/scheduled` | Scheduled messages | → editor |
| `/hosting/calendar` | Calendar | booking bar → `/hosting/reservations/[code]`, settings → sidebar |
| `/hosting/multicalendar` | Multi-calendar | row → single calendar |
| `/hosting/listings` | Listings index | row → editor, preview → `/rooms/[slug]` |
| `/hosting/listings/new` | Create listing | finish → editor |
| `/hosting/listings/[id]/editor` | Listing editor | preview, calendar, insights |
| `/hosting/reservations` | Reservations | row → detail |
| `/hosting/reservations/[code]` | Reservation detail | message, alter, cancel, resolution |
| `/hosting/insights` | Insights | opportunity CTA → pricing / calendar / editor |
| `/hosting/earnings` | Earnings | payout → reservations, `Transaction history` |
| `/hosting/transaction-history` | Ledger | row → reservation |
| `/hosting/reviews` | Reviews | review → reservation, respond |
| `/hosting/tasks` · `/hosting/tasks/[id]` | Tasks | → reservation, listing |
| `/hosting/teams` | Teams | invite, permissions matrix |
| `/hosting/guidebooks/*` | Guidebooks | → listing attach |
| `/hosting/settings/*` | Settings | row → sub-page |

**Route ownership:** each row above belongs to exactly one module's `routes`
array. The shell has no route table of its own.

---

## 6.3 The click graph — where every primary action lands

```
TODAY
 ├ Needs attention · Accept ─────▶ reservation confirmed, card dissolves,
 │                                 toast with "View reservation" link
 ├ Needs attention · Decline ────▶ reason sheet ▶ confirm (shows rate impact)
 ├ Needs attention · Reply ──────▶ inline composer; expand ▶ /hosting/inbox/[t]
 ├ Reservation card ─────────────▶ /hosting/reservations/[code]
 ├ Reservation · Message ────────▶ /hosting/inbox/[thread]
 └ Next step tile ───────────────▶ owning module's deep link

CALENDAR
 ├ Day cell ─────────────────────▶ select + open editing sidebar/sheet
 ├ Drag range ───────────────────▶ multi-day selection, same editor
 ├ Booking bar ──────────────────▶ /hosting/reservations/[code]
 ├ Sidebar · Save ───────────────▶ optimistic calendar_days write + undo toast
 ├ Availability settings ────────▶ accordion sidebar (listing-level writes)
 └ Sync calendars ───────────────▶ iCal import/export sheet

LISTINGS
 ├ Row ──────────────────────────▶ /hosting/listings/[id]/editor
 ├ Preview as guest ─────────────▶ /rooms/[slug] (new tab on web)
 ├ Status pill ──────────────────▶ status changer (explains search impact)
 ├ Duplicate ────────────────────▶ new draft listing ▶ editor
 └ Bulk select ▶ action ─────────▶ confirmation naming the exact row count

LISTING EDITOR
 ├ Section card ─────────────────▶ swaps right pane (web) / pushes screen (app)
 ├ Any field change ─────────────▶ autosave, inline "Saved", completeness ring updates
 ├ Photo drag ───────────────────▶ reorder, first = cover
 └ Preview listing ──────────────▶ guest page with pending edits applied

INBOX
 ├ Thread row ───────────────────▶ conversation; marks read (last_read_at)
 ├ Accept / Decline (pinned bar) ▶ as Today
 ├ Saved reply ──────────────────▶ inserts template with variables substituted
 └ Context header link ──────────▶ reservation / listing / guest profile

INSIGHTS
 ├ KPI tile ─────────────────────▶ that metric's detail chart
 ├ Opportunity CTA ──────────────▶ the exact screen + prefilled state that fixes it
 └ Export ───────────────────────▶ CSV/PDF of the visible rows

EARNINGS
 ├ Payout row ───────────────────▶ included reservations (expand)
 ├ Reservation ──────────────────▶ /hosting/reservations/[code]
 └ Payout methods ───────────────▶ /hosting/settings/payouts

RESERVATION DETAIL
 ├ Message guest ────────────────▶ /hosting/inbox/[thread]
 ├ Change reservation ───────────▶ alteration flow ▶ new quote ▶ guest approval
 ├ Cancel ───────────────────────▶ reason ▶ penalty preview ▶ confirm ▶ calendar frees
 ├ Request money ────────────────▶ resolution flow (amount, evidence)
 └ Send check-in info ───────────▶ prefilled composer from the arrival guide
```

---

## 6.4 Guest-side click graph (the loop that feeds the dashboard)

```
Search ▶ card ▶ listing ▶ dates+guests ▶ quote ▶ Reserve
   │                                               │
   │                              Instant Book ────┴──▶ reservations.confirmed
   │                                                        │
   └──────────────── Request to book ──▶ request_pending ───┤
                                                            ▼
                                        HOST: Today "Needs attention" card
                                                            │
                                    Accept ─────────────────┴──▶ confirmed
                                                            │
                                                            ▼
                              calendar_days blocked · thread created ·
                              scheduled_messages armed · task_rules fire ·
                              payout scheduled · Today reservation tabs update
```

This is the whole product in one diagram: **a guest action creates host work,
and the dashboard is the queue of that work.**
