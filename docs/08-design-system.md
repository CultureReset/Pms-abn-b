# 08 — Design System

Both platforms consume the same tokens from `packages/ui-tokens`. Tokens are
**data** — a JSON source of truth compiled to CSS custom properties for web and
a JS theme object for React Native. A colour never appears as a literal in a
component on either platform.

## 8.1 Tokens

**Colour** — semantic, never literal. `bg.default`, `bg.subtle`, `bg.raised`,
`fg.default`, `fg.muted`, `fg.onAccent`, `border.default`, `border.strong`,
`accent.default/hover/subtle`, and status ramps `success`, `warning`, `danger`,
`info`. Each has a light and dark value; components reference the role.

**Calendar-specific roles** (because this is where colour carries meaning):
`cal.available`, `cal.booked`, `cal.blocked`, `cal.past`, `cal.selected`,
`cal.customPrice`. Each pairs with a **pattern** token so state is never
colour-only.

**Type scale** — `display`, `h1`–`h4`, `body`, `bodySm`, `caption`, `overline`,
each with size / line-height / weight / letter-spacing.

**Space** — 4px base: `0.5, 1, 1.5, 2, 3, 4, 6, 8, 12, 16` × 4px.

**Radius** — `sm 8 · md 12 · lg 16 · xl 24 · full`.

**Elevation** — `flat · raised · overlay · modal` (shadow on web, elevation on
Android).

**Motion** — `fast 120ms · base 200ms · slow 320ms`, easing
`standard · decelerate · accelerate`. All animations respect
`prefers-reduced-motion` / `isReduceMotionEnabled`.

## 8.2 Primitive components (shared vocabulary, per-platform implementation)

`Button` (primary/secondary/ghost/danger × sm/md/lg, with `loading` and
`icon`) · `IconButton` · `Input` · `Textarea` · `Select` · `Combobox` ·
`Stepper` · `Toggle` · `Checkbox` · `Radio` · `Slider` · `RangeSlider` ·
`DatePicker` · `DateRangePicker` · `Card` · `Sheet` (web: side panel;
Android: bottom sheet) · `Modal` · `Popover` · `Tooltip` · `Tabs` ·
`Accordion` · `Table`/`DataList` · `Pagination` · `Badge` · `Pill` ·
`Avatar` · `Rating` · `ProgressRing` · `Skeleton` · `EmptyState` ·
`ErrorState` · `Toast` · `Banner` · `PhotoCarousel` · `MapView` ·
`PriceDisplay` · `CurrencyInput`.

`Sheet` is the key abstraction: one API, two idioms. A screen written against
`Sheet` needs no platform branching.

## 8.3 Domain components (built from primitives, shared behaviour)

`ListingCard` · `ListingRow` · `ReservationCard` · `ReservationTimeline` ·
`CalendarGrid` · `CalendarDayCell` · `CalendarEditor` · `PriceBreakdown` ·
`QuoteSummary` · `ThreadRow` · `MessageBubble` · `Composer` · `KpiTile` ·
`MetricChart` · `OpportunityCard` · `TaskCard` · `ChecklistItem` ·
`AmenityGrid` · `PhotoTour` · `ReviewCard` · `RatingBreakdown` ·
`StatusPill` · `ScopeSelector` · `FilterBar`.

## 8.4 Charts

Follow the project's dataviz conventions. Specifically here:

- Money charts are bars; trends over time are lines; occupancy is a heat strip.
- Comparison periods render as a muted overlay, never a second saturated series.
- Every chart has an accessible table equivalent behind a "View as table"
  control — this is also the CSV export source.
- Axes always labelled with units and currency; no naked numbers.
- Colour is never the only encoding: series are also distinguished by direct
  labelling at the line end rather than a detached legend.

## 8.5 Content rules

- Sentence case everywhere. No title case, no ALL CAPS outside `overline`.
- Numbers formatted per locale via `Intl`; never string-concatenated.
- Dates in the **listing's** timezone, always labelled when ambiguous.
- Money always with an explicit currency code when more than one is in play.
- Empty states name the action, not the absence: "Add your first listing", not
  "No listings found".
- Destructive confirmations state the consequence in numbers, not adjectives.

## 8.6 Accessibility floor

WCAG 2.2 AA. Contrast ≥ 4.5:1 for text and ≥ 3:1 for UI boundaries and chart
marks. Every interactive element reachable and operable by keyboard (web) and
TalkBack (Android). Focus is always visible. Touch targets ≥ 44dp. Form errors
are announced and programmatically associated with their field. Motion is
reducible. State is never conveyed by colour alone — the calendar in particular
pairs every colour with a pattern and a text label.
