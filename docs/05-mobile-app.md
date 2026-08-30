# 05 — The Android App (Expo / React Native)

One app, two modes: **Travelling** and **Hosting**. Same core packages as web
(doc 01), same data, same permissions — a different view layer, and a different
set of assumptions about attention, connectivity and thumbs.

Stack: Expo (managed) · expo-router (file-based, mirrors web routes) ·
React Native Reanimated + Gesture Handler · FlashList · MMKV (cache) ·
expo-notifications · expo-image · react-native-maps.

---

## 5.1 What changes from web, and why

| Web | Android | Reason |
|---|---|---|
| Header nav | Bottom tab bar | Thumb reach; 5 targets max |
| Hover states | Long-press | No pointer |
| Sidebars | Bottom sheets | Vertical space is the scarce axis |
| Modals | Full-screen pushes or sheets | Small viewport |
| Multi-column | Single column, always | Width is fixed |
| Tables | Cards | Horizontal scroll is hostile on mobile |
| Right-click menus | Long-press → action sheet | Platform idiom |
| Assumed online | Offline-first | Hosts and cleaners work in basements and stairwells |
| Save buttons | Auto-save + sheet dismissal | Interruption is the norm |

**Shared exactly:** every type, every validation rule, every query key, every
permission check, every price calculation, every string key. If a rule differs
between platforms, it is a bug.

---

## 5.2 Travelling mode — tabs

`Explore · Wishlists · Trips · Messages · Profile`

### Explore
Search pill at top → tapping opens the **search sheet**: Where (recent, nearby,
map region picker) → When (calendar with flexible chips) → Who (steppers), each
a step in one sheet with a persistent `Search` button.
Below the pill: category chips (horizontally scrollable) and a single-column
card feed. Cards are full-bleed with swipeable photo carousels and a heart.
`Map` FAB floats bottom-centre → full-screen map with a bottom carousel of
result cards synced to the visible bubbles.

**Filters** open as a full-screen sheet with the same groups as web (doc 03
§3.3), a sticky footer showing `Clear all` and `Show N places`.

### Listing detail
Full-bleed photo pager with a page counter; a translucent back/share/save
overlay. Content scrolls under it. **Sticky bottom bar:** price + rating left,
`Reserve` right. Tapping opens the date/guest sheet; confirming opens checkout.
Each expandable section ("Show all amenities", "Show all reviews") pushes a
full screen rather than a modal, so the Android back gesture works naturally.

### Trips
Cards by status. Trip detail scrolls: status banner, countdown, address with a
`Directions` button that hands off to Maps, arrival guide accordions, wifi and
door code with **copy-to-clipboard** buttons, host contact row, price
breakdown, and the change/cancel actions. Arrival guide is **cached for
offline** — the guest will need it exactly when they have no signal.

### Messages
Thread list → conversation. Native keyboard-avoiding composer, attachment
sheet (camera / library / file), pull-to-refresh, and typing indicators.

### Profile
Account rows, `Switch to hosting`, settings, help, log out.

---

## 5.3 Hosting mode — tabs

`Today · Calendar · Listings · Messages · Menu`

Switching modes is a single row in `Menu` / `Profile`; it swaps the tab set and
the root route, keeping the session.

### Today (mobile)
Same four blocks as web (doc 04 §4.1), rendered as a vertical feed of cards.
Differences:
- **Needs attention** cards are swipeable: swipe right to act (accept/reply),
  swipe left to snooze. Both show an undo toast.
- The reservation tab strip is a horizontally scrollable chip row.
- Pull-to-refresh at the top; a "last updated" line when data is from cache.

### Calendar (mobile)
The hardest screen to get right on a small display.

- **Default view:** a vertically scrolling continuous month list (not paged),
  with a sticky month header and a "today" jump button.
- **Cell:** date number, price beneath, a coloured bar for booked ranges, hatch
  for blocked. Compact but the price must remain legible — it is the number
  hosts scan for.
- **Tap** a day → selects and raises a **bottom sheet** at ~40% height with the
  day's state. **Tap-drag** or tap a second day with the range toggle on →
  range select.
- The sheet expands to full height by dragging, revealing the full edit set
  (availability, price, apply-to, min/max nights, note).
- **Agenda view** toggle: a chronological list of reservations and blocks —
  often more useful than a grid on a phone.
- **Multi-calendar** is deliberately *not* a grid on mobile; it is a per-listing
  list with an occupancy strip, and bulk edits are a dedicated flow.

### Listings (mobile)
Card list with thumbnail, title, status pill and completeness ring.
Tap → listing editor as a **list of section rows**, each pushing a full screen.
Photo management uses the native picker, supports multi-select upload with a
progress row per file, and drag-to-reorder via long-press.

### Messages (mobile)
As travelling mode, plus the reservation context header (collapsible), the
pinned accept/decline bar for pending requests, and saved-reply insertion from
a sheet.

### Menu
Rows: Insights · Earnings · Reservations · Reviews · Tasks · Teams ·
Guidebooks · Transaction history · Settings · Help · Switch to travelling.
Each pushes a screen. Insights and Earnings use compact chart variants
(single-metric cards with a sparkline; tapping a card opens the full chart in
landscape-capable full screen).

---

## 5.4 Mobile-specific systems

### Navigation
- **expo-router** file tree mirrors the web route table (doc 06) so a deep link
  resolves identically on both platforms.
- Hardware back and the swipe-back gesture must always work. Never trap the
  user in a modal without a visible dismiss.
- Tab state is preserved per tab (each tab keeps its own stack).

### Push notifications
Registered per `notification_preferences`. Every notification carries a
`deep_link` that resolves to a screen with full params. Categories with
**actions**: a booking request notification offers `Accept` / `Decline`
inline; a message offers `Reply` with inline text input.

### Offline
- Reads served from MMKV-persisted query cache; screens render with a
  "Showing saved data" banner when stale.
- Writes go to a **mutation queue** with idempotency keys, replayed on
  reconnect in order, with per-item conflict handling (server wins on
  calendar/price; a conflict toast offers to review).
- Explicitly offline-capable: arrival guides, today's reservations, task
  checklists, message drafts.

### Camera & media
Task checklist photos, listing photos, and message attachments all go through
one media pipeline: capture/pick → client-side resize → background upload with
retry → optimistic local preview.

### Performance budget
Cold start < 2s to first meaningful paint; list scroll at 60fps via FlashList
with stable `getItemType`; images through expo-image with blurhash placeholders
and explicit sizes; no unstable inline props in list rows.

### Accessibility
Minimum 44dp touch targets; every icon-only control has an
`accessibilityLabel` from i18n; dynamic type respected up to 200% with layouts
that reflow rather than clip; TalkBack order tested per screen; colour never
the sole carrier of state (calendar cells pair colour with pattern and text).
