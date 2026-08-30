# 11 — Android Screen Catalog: System & Traveller

The complete Android surface, screen by screen. Every screen has a stable ID,
an expo-router path, and a specification of its app bar, body, every control,
its gestures, its four required states, and its exits.

**Screen ID scheme:** `SYS` system & auth · `TRV` traveller · `HST` hosting
(doc 12) · `FLD` field (doc 10).

**Universal rules — true for every screen below, stated once:**

| Rule | Detail |
|---|---|
| Back | Hardware back and edge-swipe always work. Never trap the user. A screen with unsaved input confirms before discarding; nothing else interrupts back. |
| App bar | Title left-aligned, 20sp. Back arrow when pushed, no arrow when a tab root. Actions right, max 2 visible + overflow. |
| Touch targets | ≥ 48dp. Icon-only controls carry an `accessibilityLabel` from i18n. |
| Four states | Every screen defines Loading (skeleton matching final layout), Empty (illustration + one sentence + one action), Error (inline, with retry), Offline (cached content + a stale banner, or a clear offline empty state). |
| Scroll | Content scrolls under a collapsing app bar where the screen has a hero; otherwise a fixed bar. |
| Insets | Respect status bar, navigation bar and IME insets. Bottom action bars sit above the gesture inset. |
| Text | Scales to 200%. Layouts reflow; nothing clips or truncates a price, date or total. |

---

# Part A — System & Entry (SYS)

## SYS-01 · Splash
`/` — Resolves session and routes. No content, no spinner longer than 600ms.
**Exits:** authed traveller → `TRV-01` · authed host with last mode = hosting →
`HST-01` · unauthed first run → `SYS-02` · unauthed returning → `TRV-01`
(browsing does not require an account).

## SYS-02 · Onboarding carousel
Three swipeable panels — search, book, host — each an illustration, a headline
and a line of body copy. Page dots. `Skip` top-right, `Get started` bottom.
**Exits:** `TRV-01`. Shown once; a flag persists.

## SYS-03 · Auth landing
**Body:** Country selector + phone field · `Continue` · divider · `Continue
with Google` · `Continue with email` · legal line with tappable Terms and
Privacy links.
**Exits:** phone → `SYS-04` · email → `SYS-06` · Google → system account picker.

## SYS-04 · OTP verification
Six-digit auto-advancing input with SMS autofill. Resend countdown (60s).
`Change number` link. Paste of a full code fills every box.
**Errors:** wrong code shakes the field and states attempts remaining; expired
code offers resend without retyping the number.
**Exits:** existing user → previous screen or tab root · new user → `SYS-05`.

## SYS-05 · Sign-up details
First name · Last name · Birthdate (date picker, age-gated with a clear reason)
· Email · Password with a strength meter · marketing consent checkbox
(unchecked by default) · `Agree and continue`.
Validation is per-field on blur; the submit button states the first blocking
problem rather than sitting silently disabled.

## SYS-06 · Email login
Email · Password · `Log in` · `Forgot password` → SYS-07.

## SYS-07 · Password reset
Email entry → confirmation screen → deep-linked reset screen with new password
and confirmation.

## SYS-08 · Permission primers
Never the raw OS dialog first. Each primer is a bottom sheet explaining the
benefit in one sentence, with `Not now` and `Continue`, and only then the OS
prompt. Primers exist for **notifications** (at first booking or first host
action, not at launch), **location** (when the user taps "Nearby" or opens a
map), **camera** (at first photo action), **photos** (at first upload).
A denied permission degrades the feature gracefully and offers a path to
Settings; it never blocks the screen.

## SYS-09 · Mode switcher
Bottom sheet listing available modes — Travelling · Hosting · Field — with the
current one ticked. Switching swaps the tab set and root route, preserving the
session. Only modes the account's roles permit are listed.

## SYS-10 · Notification centre
Grouped list (Today / This week / Earlier). Row: icon, title, body, relative
time, unread dot. Tap → the notification's `deep_link`. Swipe to dismiss.
App bar actions: `Mark all read`, `Notification settings`.

## SYS-11 · Global search
Full-screen search over listings, reservations, messages and, in hosting mode,
listings and guests. Recent searches, then live results grouped by type.

## SYS-12 · Offline screen
Shown only when a screen has no cached content at all. Illustration, "You're
offline", one line on what still works (trips, arrival guides, task
checklists), and `Try again`.

## SYS-13 · Force update
Blocking screen when the installed version is below the minimum supported.
Explains why, with a single `Update` button to the Play Store listing. Used
only for security or breaking-API releases.

## SYS-14 · In-app web view
For help articles, legal documents and third-party payment steps. Custom Tabs
where possible; app bar shows the origin domain so the user always knows where
they are.

---

# Part B — Traveller (TRV)

## TRV-01 · Explore *(tab root)*
**App bar:** search pill — `Where to?` with `Anywhere · Any week · Add guests`
beneath. Right: filter icon with an active-count badge.
**Body:** horizontally scrollable category chips (icon + label) → single-column
card feed → `Map` FAB, bottom-centre.

| Control | Action |
|---|---|
| Search pill | Opens `TRV-02` search sheet |
| Category chip | Filters the feed; the selected chip fills; state is in the route params |
| Card photo carousel | Swipe horizontally; dots indicate position; does not trigger navigation |
| Heart | Signed out → `SYS-03`. Signed in → `TRV-19` wishlist picker sheet. Optimistic fill with rollback |
| Card body | → `TRV-05` listing detail |
| Filter icon | → `TRV-04` |
| Map FAB | → `TRV-06` |

**Gestures:** pull-to-refresh · infinite scroll with a skeleton footer · scroll
position restored on return.
**States:** skeleton cards · "No places match" with the single most restrictive
filter named and a one-tap removal · inline retry · cached feed with a stale
banner.

## TRV-02 · Search sheet
A single full-height sheet with three sequential steps, each collapsible, and a
persistent bottom bar (`Clear all` · `Search`).

**Step 1 Where** — search field with autocomplete; `Nearby` (triggers the
location primer); recent searches; region cards.
**Step 2 When** — tabs `Dates` / `Months` / `Flexible`. Dates: a vertically
scrolling multi-month calendar, tap start then end, with flexibility chips
(±1/±2/±3/±7 days). Months: a duration dial and a start month. Flexible:
weekend / week / month chips plus month multi-select.
**Step 3 Who** — steppers for Adults, Children, Infants, Pets, each with an
explanatory line. Infants never count toward capacity.

`Search` → `TRV-03`.

## TRV-03 · Search results
**App bar:** compact pill echoing the query; tap to reopen `TRV-02`. Right:
filters with count badge.
**Body:** result count + sort control, then the card feed. `Map` FAB.
Sort options: Recommended · Price low→high · Price high→low · Rating ·
Distance.

## TRV-04 · Filters
Full-screen sheet. Groups in order: Type of place (segmented) · Price range
(dual-handle slider over a live histogram of the current results, plus numeric
min/max) · Rooms and beds (stepper rows) · Amenities (grouped checkboxes with
`Show all`) · Booking options (Instant Book, Self check-in, Allows pets) ·
Standout stays · Property type (icon tiles) · Accessibility features (grouped)
· Host language.
**Sticky footer:** `Clear all` left, `Show N places` right — the count updates
live on every change, without closing the sheet. That live count is the
feedback loop that makes filtering comprehensible.

## TRV-05 · Listing detail
**App bar:** transparent over the photo pager; back, share and save render as
circular scrims. Solidifies to an opaque bar with the listing title on scroll.
**Body, in order:**

| Block | Contents and behaviour |
|---|---|
| Photo pager | Full-bleed, swipeable, `n/N` counter. Tap → `TRV-07` photo tour |
| Title | H1, then rating · review count (tap → `TRV-09`) · location |
| Overview | "Entire home in {city}", capacity row, host row (tap → `TRV-12`) |
| Highlights | Up to 3 icon rows, rule-selected |
| Description | ~4 lines then `Show more` → `TRV-16`. Translation toggle when applicable |
| Where you'll sleep | Horizontally scrollable bed cards |
| Amenities | 6 shown, `Show all N amenities` → `TRV-08` |
| Availability | Two-month calendar; tap a range to set dates |
| Reviews | Rating summary, six category bars, 3 review cards, `Show all` → `TRV-09` |
| Location | Approximate-circle map (tap → full map), neighbourhood text |
| Meet your host | Host card, response rate and time, `Message host` |
| Things to know | Three collapsed groups → `TRV-10` rules, `TRV-11` cancellation, safety |

**Sticky bottom bar:** price + `night` and rating left; `Reserve` right. Before
dates are chosen the button reads `Check availability`.
**Exits:** `Reserve` → `TRV-13` date sheet if dates unset, otherwise `TRV-14`.

## TRV-06 · Map results
Full-screen map with price bubbles. Bottom carousel of result cards synced to
the visible bubbles — swiping the carousel pans the map and vice-versa.
`Search this area` chip appears after a pan. `List` FAB returns.

## TRV-07 · Photo tour
Room rail across the top, scrollable gallery beneath grouped by room, with
captions and bed configuration. Pinch to zoom; swipe down to dismiss.

## TRV-08 · All amenities
Grouped list. Unavailable amenities render struck through with a reason.

## TRV-09 · All reviews
Rating summary, category bars, search-within-reviews field, sort control, and
a paginated list. Each card: avatar, name, date, body with `Show more`, and any
host response indented beneath.

## TRV-10 · House rules · TRV-11 · Cancellation policy · TRV-16 · Full description
Simple pushed detail screens. The cancellation screen renders the **actual
dates and refund amounts** for the currently selected stay, not the generic
policy text — this is the difference between a policy a guest can act on and
one they cannot.

## TRV-12 · Host profile
Avatar, name, Superhost badge, verifications, years hosting, about, languages,
response stats, reviews received, and their other listings.

## TRV-13 · Date & guest sheet
Calendar with unavailable dates disabled and minimum-stay violations disabled
with an explanatory tooltip. Guest steppers below. Live total updates as the
selection changes. `Clear` and `Save`.

## TRV-14 · Checkout
Scrolling sections with a sticky bottom bar showing the total and the primary
action.
1. Trip summary — listing thumbnail, dates, guests; each row has an edit
   affordance returning to the right control.
2. Required for your trip — conditional verification steps, message to host.
3. Choose how to pay — pay in full / part now with the second charge date shown
   / instalments where eligible.
4. Payment method — saved methods, `Add payment method` → `TRV-15`.
5. Coupons and credits.
6. Cancellation policy — the real dates.
7. Ground rules — acknowledgement checklist.
8. `Confirm and pay` / `Request to book`.

**Failure handling:** declined card retries in place with no data loss ·
listing became unavailable shows alternatives and the dates that still work ·
price changed shows an explicit before/after diff requiring re-confirmation ·
expired quote refreshes silently if unchanged, prompts if not.

## TRV-15 · Add payment method
Card number with live type detection, expiry, CVV, postal code, country,
billing address, `Save for future` toggle. PCI fields go through the
processor's SDK; the app never holds a raw PAN.

## TRV-17 · Booking confirmation
Success state, confirmation code, dates, `Add to calendar`, `Message host`,
`View trip`. Where notifications are not yet granted, this is the natural place
for the primer — the value is now obvious.

## TRV-18 · Trips *(tab root)*
Segmented control: Upcoming · Past · Cancelled. Trip cards with photo, title,
dates and a status chip.

## TRV-20 · Trip detail
Status banner with countdown · address with `Directions` · check-in and
checkout times · arrival guide accordions · wifi and door code rows with copy
buttons · host contact row (`Message`, masked `Call`) · reservation details and
price breakdown · `Get receipt` · `Change reservation` → `TRV-21` ·
`Cancel reservation` → `TRV-22` · `Report an issue`.
**Offline:** this screen and its arrival guide are cached. They are needed
precisely when signal is worst.

## TRV-21 · Request alteration
New dates and/or guests, a live recalculated quote showing the difference, an
optional message, and `Send request`. Explains that the host must accept.

## TRV-22 · Cancel reservation
Reason selection, then the **exact refund amount and date** from the policy,
then a confirmation requiring an explicit second tap. Never a single-tap
cancel.

## TRV-23 · Write a review
Steps: overall stars · six category ratings · public comment · private note to
host · `Submit`. Explains double-blind release in one line.

## TRV-19 · Wishlist picker sheet · TRV-24 · Wishlists *(tab root)* · TRV-25 · Wishlist detail
Picker: existing lists with counts, `Create new`. Detail: list/map toggle,
per-item notes, long-press to reorder, swipe to remove, `Invite`, `Share`, and
an applied date range that prices the whole list.

## TRV-26 · Messages *(tab root)* · TRV-27 · Thread
List rows: avatar, name, listing thumbnail, snippet, time, unread dot.
Thread: reservation context header (collapsible), message stream with system
events inline, keyboard-avoiding composer, attachment sheet (camera / library /
file), and a translate toggle when locales differ.

## TRV-28 · Profile *(tab root)*
Header with avatar and name → `TRV-29`. Rows: Account settings · Payments ·
Notifications · Privacy · Language and currency · Accessibility ·
`Switch to hosting` (→ SYS-09) or `Become a host` · Help · Give credit ·
Log out.

## TRV-29 to TRV-36 · Account settings sub-screens
Personal info (per-field inline edit) · Login and security (password, 2FA,
active devices with revoke) · Payments and payouts · Taxes · Notifications
(the type × channel matrix) · Privacy and sharing · Global preferences ·
Accessibility. Each is a pushed screen; each field edits in place and patches
only itself.
