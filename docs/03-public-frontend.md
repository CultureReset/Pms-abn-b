# 03 — The Public Front End (Guest Side)

Everything a signed-out or travelling user sees. This is the demand side; the
host dashboard (doc 04) is the supply side's control surface over it.

Each screen is specified as: **Purpose → Layout → Every control → What each
control does → Data read/written → Tables → Modularity note.**

---

## 3.1 Global Chrome

### Header (web)

| Zone | Element | Behaviour |
|---|---|---|
| Left | Logo | → `/` |
| Centre | **Search pill** (collapsed) | Shows `Anywhere · Any week · Add guests` until a search exists, then echoes the active query. Click expands the search bar. |
| Right | Mode tabs | `Homes` / `Experiences` / `Services` — swaps the search schema and result renderer |
| Right | Currency & language globe | Opens modal: language list (`taxonomy_locales`), region, currency (`taxonomy_currencies`) |
| Right | `Become a host` | → `/host/onboarding` (or `/hosting` if already a host) |
| Right | Avatar / hamburger | Account menu |

**Account menu, signed out:** Sign up · Log in · Help centre · Become a host.
**Account menu, signed in:** Messages · Trips · Wishlists · Manage listings ·
Account · Help · Log out.

**Scroll behaviour:** past ~80px the expanded search collapses back into the
pill and the header shrinks. On the results page the header stays sticky with
the category row and filter bar beneath it.

### Search bar (expanded)

Three or four segments, each opening its own popover. Only one segment is
active at a time; the active segment is visually raised.

| Segment | Popover | Writes |
|---|---|---|
| **Where** | Recent searches, "Nearby", region cards, then autocomplete as you type (places API) | `location_text`, `place_id`, `bounds` |
| **Check in / Check out** | Two-month calendar; tabs `Dates` / `Months` / `Flexible`; flexible chips ±1/±2/±3/±7 days; month-length slider for the Months tab | `checkin`, `checkout`, `flex_days` |
| **Who** | Steppers: Adults (≥1), Children (2–12), Infants (<2), Pets. Infants don't count toward `max_guests`; pets check the pets house rule | `adults`, `children`, `infants`, `pets` |
| **Search** button | Magnifier; label expands to "Search" when a segment is open | Navigates to `/s/[location]` with query string |

**All query state lives in the URL.** Sharing a URL reproduces the exact
result set. This also makes back/forward correct for free.

### Footer

Four column groups (Support, Hosting, Airbnb-equivalent/Company, and a legal
strip with currency, language, and social). Column contents come from a
`footer_links` config, not JSX.

### Mobile header
The pill only. Tapping it pushes a full-screen search sheet (doc 05, §5.2).

---

## 3.2 Home / Explore — `/`

**Purpose:** inspire, and get the user into a search.

**Layout:** header → category row → listing grid → footer.

- **Category row:** horizontally scrollable icon+label chips (Beachfront,
  Cabins, Amazing views, Tiny homes, …) with chevron scroll buttons on web.
  Selecting a category filters and pushes `?category=`. Categories are rows in
  a taxonomy table with an icon key and a filter predicate — **not** a
  hard-coded array.
- **`Display total before taxes` toggle** sits at the row's right end, next to
  the Filters button. Flips card price between nightly and all-in total.
- **Listing grid:** responsive 1→6 columns. Infinite scroll with a skeleton
  grid; the scroll position is restored on back-navigation.

### Listing card — every element

| Element | Detail |
|---|---|
| Photo carousel | Swipe on touch, arrows on hover (web). Dot indicators, max 5. Lazy-loaded, blurhash placeholder |
| Wishlist heart | Top-right. Signed out → auth modal. Signed in → wishlist picker popover; optimistic fill |
| Badge | `Guest favourite`, `Superhost`, or `Rare find`. Rules live in config |
| Title line | `{city}, {region}` or listing title depending on surface |
| Subtitle | Distance, or dates, or "N beds" — configurable per surface |
| Price | `{price} night`, or total when the toggle is on; strikethrough original if discounted |
| Rating | ★ + numeric + review count; hidden under 3 reviews |

Card click → listing page. **Web opens in a new tab by default** (it is an
`<a>`), which matters because comparison shopping is the core guest behaviour.

**Tables:** `listing_search_index`, `wishlists`, `wishlist_items`.

---

## 3.3 Search Results — `/s/[location]`

**Purpose:** let a guest narrow thousands of listings to a shortlist.

**Layout (web):** sticky header + category row + filter bar; then a **split
view** — scrollable result list left (~60%), sticky map right (~40%). A
`Show map` / `Show list` toggle switches to full-bleed on smaller widths.

### Filter bar
Category row, `Filters` button (with a count badge of active filters),
`Display total before taxes` toggle, and a result count + sort control.

### Filters modal — every group

| Group | Controls |
|---|---|
| **Type of place** | Segmented: Any / Room / Entire home |
| **Price range** | Dual-handle histogram slider + min/max numeric inputs. Histogram is the real price distribution of the current result set |
| **Rooms and beds** | Stepper rows: Bedrooms, Beds, Bathrooms — each `Any 1 2 3 4 5 6 7 8+` |
| **Amenities** | Grouped checkbox grid (Essentials, Features, Location, Safety) with `Show all` expansion. Rendered from `taxonomy_amenities` grouped by `group` — the modal has no amenity list in code |
| **Booking options** | Instant Book, Self check-in, Allows pets |
| **Standout stays** | Guest favourite, Superhost |
| **Property type** | House, Apartment, Guesthouse, Hotel (icon tiles) |
| **Accessibility features** | Step-free entrance, wide doorway, roll-in shower, ceiling hoist, … grouped by area |
| **Host language** | Checkbox list from `taxonomy_locales` |
| Footer | `Clear all` (left) · `Show N places` (right, live-updating count) |

The modal recounts results on every change **without closing** — the count
button is the feedback loop.

### Map pane
- Price bubbles per listing; selected bubble inverts colour.
- Hovering a card highlights its bubble and vice-versa (shared hover state).
- **`Search as I move the map` checkbox** — when on, panning refetches with new
  bounds; when off, a `Search this area` button appears after a pan.
- Clustering above a zoom threshold; clicking a cluster zooms in.
- Clicking a bubble opens a mini listing card anchored to it.

### Empty / sparse states
Zero results → suggestions to remove the most restrictive filter (computed:
which single filter, if dropped, yields the most results), widen dates, or
expand the map area. Never a bare "No results".

**Tables:** `listing_search_index`, `search_queries`, `calendar_days` (for
date-filtered availability and price).

---

## 3.4 Listing Detail — `/rooms/[slug]`

**Purpose:** convert. The densest page in the product.

**Layout (web):** title block → photo grid → two columns (details left, sticky
booking card right) → full-width sections below.

### Section by section

**1. Title block** — H1 title. Action row right: `Share` (modal: copy link,
email, messaging apps) and `Save` (wishlist picker).

**2. Photo grid** — hero left, 2×2 right. `Show all photos` button opens the
**photo tour modal**: left rail of rooms (`listing_rooms`), right a scrollable
gallery grouped by room, with captions and bed configuration per room.

**3. Overview** — "Entire home in {city}" + `{guests} · {bedrooms} · {beds} ·
{baths}`. Host row: avatar, "Hosted by {name}", Superhost badge, hosting
duration.

**4. Highlights** — up to 3 icon rows chosen by rule (Self check-in, Great
location, Free cancellation before {date}).

**5. Description** — truncated to ~250 chars with `Show more` → modal with the
full sectioned description. Translated with a "Translated automatically —
show original" toggle when `is_machine_translated`.

**6. Where you'll sleep** — one card per bedroom with bed configuration.

**7. What this place offers** — amenity grid, 10 shown, `Show all N amenities`
→ modal grouped by category. Unavailable amenities render struck through.

**8. Availability calendar** — 2 months side by side, forward/back arrows.
Unavailable dates disabled; minimum-stay violations disabled with a tooltip.
Selecting a range here syncs to the booking card. `Clear dates` link.

**9. Reviews** — overall rating, review count, then the six category bars
(`review_category_ratings`), then a paginated 2-column list of reviews with
avatar, name, date, body (truncated + `Show more`) and any host response.
`Show all N reviews` → modal with search-within-reviews and sort.

**10. Location** — map centred on an **approximate circle**, not the exact
point, until booking is confirmed. Neighbourhood description below. Exact
address is released post-confirmation only.

**11. Meet your host** — host card (photo, reviews, rating, years hosting,
verified badges), about text, response rate and time, `Message host` button.

**12. Things to know** — three columns: House rules, Safety & property,
Cancellation policy. Each with `Show more` → modal.

### The booking card (sticky right column)

The most important component on the guest side.

| Element | Behaviour |
|---|---|
| Price line | `{price} night`; strikethrough if a discount applies |
| Date inputs | `CHECK-IN` / `CHECKOUT` cells; click opens the 2-month picker popover |
| Guest selector | Opens steppers; enforces `max_guests`; shows "N guests maximum" and pet-policy note |
| CTA | `Reserve` (Instant Book) or `Request to book`. Before dates are chosen: `Check availability` |
| Reassurance | "You won't be charged yet" |
| **Price breakdown** | Appears once dates are valid: `{price} × {n} nights`, weekly/monthly discount, cleaning fee, service fee, taxes, then a bold **Total**. Each line has an info tooltip |
| Report listing | Small link at the bottom |

**Critical rule:** the breakdown is rendered from a **server quote**
(`quotes` row), never computed client-side. A local estimate may render
instantly, greyed, and is replaced by the authoritative quote.

**Mobile equivalent:** the card becomes a **fixed bottom bar** — price + rating
left, `Reserve` right — that opens the date/guest sheet.

**Tables:** `listings`, `listing_photos`, `listing_rooms`, `listing_amenities`,
`listing_house_rules`, `listing_safety_items`, `calendar_days`, `reviews`,
`review_category_ratings`, `review_responses`, `user_profiles`, `quotes`.

---

## 3.5 Booking / Checkout — `/book/stays/[listingId]`

**Purpose:** take payment with zero surprises.

Two columns: form left, sticky trip summary right (listing thumbnail, dates,
guests, full price breakdown — each editable via a pencil that returns you to
the relevant control).

**Steps (a single scrolling page with anchored sections, not a wizard):**

1. **Your trip** — Dates (edit → picker), Guests (edit → steppers).
2. **Required for your trip** — conditional: phone verification, government ID,
   a message to the host (request-to-book only), trip purpose.
3. **Choose how to pay** — Pay in full / Pay part now, part later (shows the
   second charge date) / Instalments where eligible.
4. **Payment method** — saved cards, add card (number, expiry, CVV, ZIP,
   country), PayPal/Wallet, billing address. Currency selector.
5. **Coupons and credits** — code input with inline validation, applied credit.
6. **Cancellation policy** — the actual tiered dates for *this* booking,
   generated from `cancellation_policies.rules`.
7. **Ground rules** — house rules acknowledgement checklist.
8. **Confirm** — `Confirm and pay` / `Request to book`. Disabled until every
   required field validates; a click on a disabled button scrolls to and
   focuses the first invalid field.

**Failure states:** card declined (retry, no data loss), listing became
unavailable mid-checkout (offer similar listings + the dates that still work),
price changed (explicit diff, must re-confirm), quote expired (silent refresh
if unchanged, prompt if changed).

**Writes:** `reservations` (`request_pending` or `confirmed`), `payments`,
`threads` + first `messages` row, `calendar_days` block.

---

## 3.6 Trips — `/trips`

Tabs: **Upcoming · Past · Cancelled**.

Each trip card: photo, listing title, host, dates, status pill, and a
context-appropriate primary action. Card → **trip detail**:

- Countdown / status banner
- Check-in & checkout times, **exact address** + directions button
- Arrival guide sections (released per `release_at_hours_before`)
- Wifi name/password with copy buttons; door code
- `Message host`, `Call host` (masked number)
- Reservation details: confirmation code, guests, price breakdown, receipt PDF
- `Change reservation` → alteration request flow
- `Cancel reservation` → shows the exact refund from the policy, requires
  reason, then confirmation
- Post-checkout: `Write a review` and `Report an issue`

**Tables:** `reservations`, `listing_arrival_guide`, `quotes`, `payments`,
`reservation_alterations`, `reviews`.

---

## 3.7 Wishlists — `/wishlists`

Grid of wishlist cards (4-photo collage, name, item count). Detail view shows a
list + map, per-item notes, drag reorder, remove, `Invite collaborators`, and
`Share`. A date range can be applied to the whole wishlist to price it out.

---

## 3.8 Guest Messages — `/messages`

Two-pane on web (thread list + conversation), stacked on mobile. Thread rows
show avatar, name, listing thumbnail, snippet, timestamp, unread dot. The
conversation pane has a reservation context header (dates, status, quick links)
above the message stream. Composer supports text, images, and templates.

---

## 3.9 Guest Account — `/account-settings`

Sections: Personal info · Login & security (password, 2FA, devices) ·
Payments & payouts (methods, coupons, credits, transaction history) ·
Taxes · Notifications (the per-type × per-channel matrix) · Privacy & sharing ·
Global preferences (language, currency, timezone) · Travel for work ·
Referral credit · Accessibility.

Every section is a row → detail page (or expanding panel on mobile), with
inline field-level editing: click a field, it becomes an input with `Save` /
`Cancel`, and only that field is patched.

---

## 3.10 Auth

Modal on web, screen on mobile. Phone-first with country selector, then
`Continue`; OTP entry; or social/email alternatives. Sign-up collects first
name, last name, birthdate, email, password, and marketing consent.
The modal never loses the page behind it — booking intent survives auth.
