# 12 — Android Screen Catalog: Hosting

The hosting mode of the Android app. Universal rules from doc 11 apply to every
screen here. Tabs: **Today · Calendar · Listings · Messages · Menu**.

---

## HST-01 · Today *(tab root)*

**App bar:** listing scope selector as the title (`All listings ▾` or the
listing name) · notification bell with badge · avatar → `SYS-09`.

**Body:** four blocks, rendered from module contributions, never a hard-coded
stack.

**Block 1 — Needs attention.** Only present when non-empty.

| Card | Inline actions | Notes |
|---|---|---|
| Booking request · expires in {h}h | `Accept` · `Decline` · `Message` | Countdown updates live |
| Unanswered message · {h}h | `Reply` (inline composer expands in the card) | Response rate is a ranked metric |
| Review a guest · {n} days left | `Write review` | → HST-31 |
| Payout method needs verification | `Verify` | → HST-27 |
| Listing incomplete | `Finish listing` | → HST-11 |
| Calendar not updated in 30 days | `Update calendar` | → HST-02 |
| Alteration request | `Accept` · `Decline` | Shows the price difference |

**Gestures:** swipe right on a card to take its primary action, swipe left to
snooze. Both show an undo toast for 10 seconds. Snoozing is a real state, not a
dismissal — the card returns.

**Block 2 — Your reservations.** Horizontally scrollable chip row: `Checking
out (n)` · `Currently hosting (n)` · `Arriving soon (n)` · `Upcoming (n)` ·
`Pending review (n)`. Beneath, reservation cards: guest avatar and name,
listing (when scope is All), dates, nights, guests, confirmation code, payout.
Tap → HST-24. Overflow → Message · Send check-in info · Add note · Cancel.

**Block 3 — Next steps.** Rule-generated tiles, each registered by its owning
module with a predicate and priority.

**Block 4 — Tips and updates.** Dismissible carousel; dismissals persist.

**States:** skeleton blocks · a genuine empty day shows "Nothing needs you
today" with the next arrival named · offline shows cached cards with a stale
banner and disables the write actions rather than failing them.

---

## HST-02 · Calendar *(tab root)*

The hardest screen to get right at phone width.

**App bar:** listing selector · view toggle (`Month` / `Agenda`) · overflow
(Availability settings, Sync calendars, Legend).

**Body — Month view.** A **continuously scrolling** month list, not paged
months, with a sticky month header and a floating `Today` chip that appears
once the current month scrolls out of view. A week row is 7 cells; a cell shows
the date number, the price beneath it, a coloured bar for booked ranges, and a
hatch for blocked. Price legibility is non-negotiable — it is the number hosts
scan for.

**Cell states:** available · booked · blocked by host · blocked by rule · past ·
today · custom price · selected. Each pairs colour with a pattern and text; no
state is conveyed by colour alone.

| Gesture | Result |
|---|---|
| Tap a day | Selects it; `HST-03` sheet rises to ~40% |
| Tap-drag | Range selection, updating the sheet header live |
| Long-press | Enters multi-select for non-contiguous days |
| Tap a booking bar | → HST-24 reservation detail |
| Drag the sheet up | Expands to full height, revealing the complete edit set |
| Pull to refresh | Re-syncs the visible months |

**Body — Agenda view.** A chronological list of reservations and blocks with
dates, guest, nights and payout. Frequently more useful than a grid on a phone,
so it is a first-class view rather than a fallback.

## HST-03 · Day/range editor sheet
**Header:** the selection, e.g. `Mar 3 – Mar 9 · 6 nights`.
**Controls:** Availability segmented (`Open` / `Blocked` — blocking requires a
reason) · Price per night (numeric, currency-prefixed, with a "why this price"
line naming the source: base, rule, smart or manual) · Apply to (`These dates
only` / `Every {weekday}` / `Custom`) · Minimum nights · Maximum nights ·
Closed to arrival · Closed to departure · Note.
**Footer:** `Reset to default` · `Save`. Saving is optimistic with an undo
toast.

## HST-04 · Availability settings
Accordion groups: Trip length · Advance notice · Preparation time ·
Availability window · Restricted check-in/out days. Each writes to the listing
and takes effect on the calendar immediately.

## HST-05 · Pricing settings
Base price · Currency · Weekend price · Smart pricing (toggle with min/max) ·
Weekly and monthly discounts · Promotions · Cleaning fee · Pet fee · Extra
guest fee and threshold · Security deposit.
A live "what a 3-night stay costs now" preview sits at the bottom so the host
sees the guest-facing consequence of every change.

## HST-06 · Calendar sync
Imported feeds (name, URL, last sync, `Sync now`, `Remove`) · `Add calendar`
with a URL field and validation · export URL with a copy button · a sync log
showing the last 20 events and any failures.

## HST-07 · Multi-listing availability
Deliberately **not** a grid. A list of listings, each row showing a 30-day
occupancy strip and an occupancy percentage. Tap → that listing's calendar.
Bulk edits are a dedicated flow (`HST-08`) rather than grid selection.

## HST-08 · Bulk calendar edit
Pick listings → pick a date range → pick the change (block, open, set price,
set minimum nights) → a confirmation stating exactly how many listing-days will
change → apply, with a progress indicator and a per-listing result.

---

## HST-09 · Listings *(tab root)*
Card list: thumbnail, title, status pill, completeness ring, base price,
rating. App bar: `+` → HST-12. Filter chip row: status, type, location.
**Long-press** enters multi-select for bulk status changes.
Card overflow: Edit · Preview as guest · Duplicate · Change status · Calendar ·
Performance · Remove.

## HST-10 · Status changer sheet
Options with plain-language consequences: `Listed` (appears in search) ·
`Snoozed` (hidden until a date you choose — includes a date picker) ·
`Unlisted` (hidden but bookable by direct link) · `Deactivated`. Each option
states its search effect; deactivation asks a reason.

## HST-11 · Listing editor
A list of section rows, each with a completion tick and a "N left" hint. Rows
push full screens (HST-11a…j). Persistent bottom bar: `Preview listing` →
renders the guest page with pending edits applied.

| # | Section screen | Contents |
|---|---|---|
| a | Photo tour | Grid with long-press reorder; per-photo overflow (caption, assign to room, set cover, delete); `Add photos` via the native picker with multi-select and a per-file upload progress row; rooms sub-screen with bed configuration |
| b | Basics | Title (50-char live counter) · property type · room type · guests · bedrooms · beds · bathrooms (0.5 steps) |
| c | Description | Sectioned fields, each with a counter; listing language |
| d | Amenities | Grouped, searchable; each a three-state control (available / not available / unspecified); some expand to sub-detail |
| e | Location | Address form with country-aware field order · draggable map pin · a preview of the approximate circle guests see · neighbourhood text · directions |
| f | Pricing | → HST-05 |
| g | Availability | → HST-04 |
| h | Policies & rules | House rules (allow/deny + detail) · check-in window · checkout time · check-in method · cancellation policy cards showing real refund tiers · Instant Book with guest requirements |
| i | Safety & property | Cameras (mandatory location disclosure), noise monitors, weapons, animals, pool/water/heights, alarms, extinguisher — each disclosed + detail |
| j | Arrival guide | Check-in instructions · directions · parking · wifi · house manual · checkout checklist · recommendations — each with a release timing control |

**Save model:** every field autosaves on blur with an inline "Saving… / Saved".
No global save button. A validation failure shows under the field and does not
save that field; nothing else is blocked.

## HST-12 · Create listing
Twelve full-screen steps with a bottom bar (`Back` · progress · `Next`) and
`Save & exit` in the app bar. A draft listing is created at step 1, so nothing
is ever lost. Hardware back maps to the previous step, not out of the flow.

Steps: property type · room type · address · basics · amenities · photos (min
5) · title · description · highlights · booking type · pricing (with a market
range visual) · review and publish (previewing the guest card and page).

`Next` is never silently disabled — it states the blocking requirement.

---

## HST-13 · Messages *(tab root)*
Filter chip row: All · Unread · Needs reply · Starred · Archived.
Rows: avatar, guest name, listing thumbnail, snippet, time, unread dot, status
chip, and an **SLA bar** that reddens as the response clock runs.
Swipe left to archive, right to mark read. Long-press for multi-select.

## HST-14 · Thread
**Collapsible context header:** guest, dates, status, code, guests, payout,
with quick actions (View reservation · Send check-in info · Pre-approve ·
Special offer).
**Pinned action bar** when a `request_pending` reservation exists: `Accept` ·
`Decline`, with a live expiry countdown.
**Stream:** bubbles with timestamps and delivery state, attachments, and system
events rendered inline so the thread reads as full history.
**Composer:** keyboard-avoiding, attachment sheet, `Saved replies` → HST-15,
translate toggle, schedule send.

## HST-15 · Saved replies sheet
Searchable template list; selecting one inserts it with variables substituted
(`{guest_first_name}`, `{checkin_date}`, `{wifi_password}`) and places the
cursor at the first remaining placeholder. `Manage templates` → HST-16.

## HST-16 · Templates · HST-17 · Scheduled messages
Template CRUD with a variable picker. Scheduled messages: list with trigger,
scope, last sent and an active toggle; editor with trigger, offset, send time
in the **listing's** timezone, body with a live preview rendered against a real
upcoming reservation, conditions, and a send-history tab.

---

## HST-18 · Menu *(tab root)*
Rows, grouped: **Manage** — Insights · Earnings · Reservations · Reviews ·
Tasks. **Organisation** — Teams · Guidebooks · Transaction history.
**Account** — Settings · Help · `Switch to travelling`.
Each row shows a badge where the owning module reports one.

## HST-19 · Insights
Segmented tabs: Overview · Opportunities · Reviews · Quality · Market.
Date-range chip row with a compare-to-previous toggle.
**Overview:** single-metric cards, each with value, delta and a sparkline —
earnings, nights booked, occupancy, ADR, RevPAR, rating, response rate,
acceptance rate, cancellation rate, views, conversion. Tap a card → HST-20.
**Opportunities:** ranked cards stating the evidence, the projected effect and
a deep-linked CTA that lands on the exact screen with state prefilled.

## HST-20 · Metric detail
Full-screen chart, landscape-capable, with a range selector, a comparison
overlay, and a `View as table` control that is also the CSV export source.

## HST-21 · Earnings
Summary cards (Paid out · Upcoming · Expected) with year-over-year deltas ·
monthly bar chart with a prior-year overlay · gross-to-net breakdown ·
`Upcoming payouts` and `Completed payouts` lists with expandable rows ·
`Transaction history` → HST-22 · `Payout methods` → HST-27.

## HST-22 · Transaction history
Tabs Completed · Upcoming · Gross earnings. Filter sheet (date range, listing,
type, currency). Rows expand to the full breakdown down to service fee, taxes,
net and payout reference. `Export CSV` sends a file via the share sheet.

## HST-23 · Reservations
Segmented tabs matching Today's chips, plus search by code or guest name and a
filter sheet.

## HST-24 · Reservation detail
The most-linked-to screen in hosting mode. Sections: header (guest, status,
copyable code, channel badge) · trip (dates, nights, times, guest breakdown,
listing) · guest (verifications, reviews, trips, member since, `Message`,
masked `Call`) · payout (full line-item breakdown, payout date and status) ·
timeline (every event from the audit log).
**Bottom sheet of actions:** Message · Send check-in instructions · Request
money → HST-26 · Change reservation → HST-25 · Cancel → HST-25b · Report a
problem · Add a note.

## HST-25 · Alteration · HST-25b · Cancel
Alteration: new dates/guests, recalculated quote with the difference stated,
message, send. Cancel: reason, then a **penalty preview** stating the guest
refund and the exact change to the cancellation rate in numbers, then an
explicit confirm.

## HST-26 · Resolution / request money
Type, amount, description, evidence photos, and a submit that explains the
guest's response window.

## HST-27 · Payout methods
List with default marker; add bank / PayPal; per-listing routing; payout
schedule preference; minimum threshold; currency. Verification states are
explicit, with the blocking reason named.

## HST-28 · Taxes
Taxpayer information, VAT/GST registration, tourist-tax setup, and downloadable
year-end documents.

## HST-29 · Reviews
Tabs: About you · Written by you · Awaiting review. Summary band with the six
category averages. Filter by rating, listing and response state.
Card → HST-30.

## HST-30 · Review detail & respond
Full review, star breakdown, private note, and a response composer with a
character counter. One response per review, editable for 48 hours. `Report
review` opens a policy-based form.

## HST-31 · Write guest review
Overall stars → six category ratings → public comment → private feedback →
`Would you host again?` → submit.

## HST-32 · Tasks
Views: List · Board · Calendar (segmented). Filter sheet: listing, assignee,
type, status, priority, date. Cards show title, listing, due time, assignee,
priority flag and checklist progress. FAB `+` → HST-34.

## HST-33 · Task detail
Description · linked reservation with the checkout time and the next check-in
(the working window) · checklist with photo-required items · attachments ·
cost · comments · status control · activity log.

## HST-34 · Create task · HST-35 · Task automation rules
Create: type, listing, title, description, due, assignee, priority, checklist
template. Rules: trigger (on checkout, on booking, recurring), offset, task
template, default assignee, listing scope, active toggle.

## HST-36 · Teams
Member cards with role and listing scope. `Invite` → email, role, listing
scope, message. Member detail: change role, change listings, resend invite,
remove. The permissions matrix is **read-only at phone width** with a note that
it is editable on the web — a 12-column matrix is not honestly usable on a
phone, and pretending otherwise is worse than deferring.

## HST-37 · Guidebooks
Guidebook list → editor (title, cover, description) → place entries (search a
place, photo, category, host tip). Attach to listings.

## HST-38 · Settings
Grouped rows → pushed sub-screens: Account · Payments and payouts · Taxes ·
Notifications (the type × channel matrix) · Hosting preferences (default
check-in/out, default rules, default cancellation policy, timezone) ·
Professional tools (capability toggles) · Connected apps and channels (with
sync status and logs) · Privacy · Global preferences · Accessibility · About
(version, licences, terms).
