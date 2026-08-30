# 13 — Android Engineering Foundation

Everything the screens in docs 10–12 sit on top of. This is what makes the
catalog buildable rather than merely describable.

## 13.1 Stack

| Concern | Choice |
|---|---|
| Runtime | Expo SDK (managed), React Native, TypeScript strict |
| Navigation | `expo-router` — file-based, mirroring the web route tree |
| Server state | TanStack Query with an MMKV-backed persister |
| Client state | Zustand for ephemeral UI state only; never for server data |
| Lists | FlashList with stable `getItemType` and fixed estimated sizes |
| Images | `expo-image` with blurhash placeholders and explicit dimensions |
| Forms | React Hook Form + the shared Zod schemas from `packages/contracts` |
| Animation | Reanimated 3 + Gesture Handler |
| Sheets | `@gorhom/bottom-sheet` behind the shared `Sheet` primitive |
| Maps | `react-native-maps` (Google provider) |
| Storage | MMKV for cache and preferences; SecureStore for tokens and access codes |
| Push | `expo-notifications` + FCM |
| Media | `expo-image-picker`, `expo-camera`, `expo-image-manipulator` |
| Errors | Sentry with release health and source maps uploaded per build |
| Testing | Jest + React Native Testing Library; Maestro for E2E flows |

## 13.2 Route tree

```
app/
  _layout.tsx                  root: providers, theme, auth gate, deep links
  index.tsx                    SYS-01 splash / router
  (auth)/                      SYS-02…07
  (traveller)/_layout.tsx      5 tabs
    explore/ search/ filters/ listing/[slug]/ book/ trips/ wishlists/ messages/ profile/
  (hosting)/_layout.tsx        5 tabs
    today/ calendar/ listings/ messages/ menu/
      insights/ earnings/ reservations/ reviews/ tasks/ teams/ settings/
  (field)/_layout.tsx          3 tabs
    schedule/ tasks/ profile/
  modal/                       sheets presented modally
```

Each tab keeps its own navigation stack, preserved across tab switches. The
mode layouts are mounted conditionally from the session's roles — a user
without a `cleaner` grant has no field routes at all, not hidden ones.

## 13.3 Deep links

Scheme `pmsabn://` plus Android App Links on the web domain, so a link in an
email or a push notification opens the app when installed and the web page when
not. Every route in doc 06 is addressable. App Links require
`assetlinks.json` served from the domain root and the matching SHA-256
fingerprint of the **upload** and **Play signing** certificates.

Every notification carries a `deep_link` with fully-resolved parameters. A cold
start from a deep link must land on the target screen with a synthesised back
stack — pressing back goes to the sensible parent, never straight out of the
app.

## 13.4 Offline and the mutation queue

**Reads.** The query cache persists to MMKV. On launch, cached data renders
immediately while a revalidation runs. A screen showing stale data says so in a
quiet bar; it does not block.

**Writes.** Every mutation carries a client-generated idempotency key and is
appended to a durable queue. On reconnect the queue replays in order.

| Conflict | Resolution |
|---|---|
| Calendar / price edited elsewhere | Server wins; a toast offers "Review changes" |
| Message send | Always accepted; ordering by server timestamp |
| Task checklist tick | Last-write-wins per item, not per task |
| Reservation state change | Rejected if the state moved; the user is shown the new state |

**Guaranteed-offline set:** arrival guides, today's and tomorrow's
reservations, assigned task checklists and their access codes, message drafts.
These are prefetched on app open and on a background schedule.

## 13.5 Push notifications

Channels (Android 8+), each separately controllable by the user:

| Channel | Importance | Examples |
|---|---|---|
| `urgent_action` | HIGH | Booking request expiring, safety alert |
| `reservations` | DEFAULT | New booking, cancellation, alteration |
| `messages` | DEFAULT | New guest message |
| `tasks` | DEFAULT | Job assigned, schedule changed |
| `money` | DEFAULT | Payout sent, payment failed |
| `insights` | LOW | Weekly summary, opportunities |
| `marketing` | MIN | Off by default, opt-in only |

Notification actions: booking request → `Accept` / `Decline`; message →
`Reply` with inline remote input. Android 13+ requires the runtime
`POST_NOTIFICATIONS` permission — requested through the SYS-08 primer at a
moment of obvious value, never at first launch.

## 13.6 Permissions

| Permission | Requested when | If denied |
|---|---|---|
| `POST_NOTIFICATIONS` | First booking or first host action | Everything works; a banner offers to enable |
| `ACCESS_COARSE/FINE_LOCATION` | "Nearby" or map use | Manual location entry; no nagging |
| `CAMERA` | First photo capture | Falls back to the library picker |
| `READ_MEDIA_IMAGES` | First upload | Camera-only path offered |
| `WRITE_CALENDAR` | "Add to calendar" only | Falls back to an .ics share |

Never requested: contacts, SMS, call log, precise background location. Each is
a Play policy risk with no product justification here.

## 13.7 Theming and design tokens

Tokens compile from the same JSON source as web (doc 08) into a JS theme.
Light and dark are both first-class and follow the system by default, with an
in-app override. Dynamic colour (Material You) is **not** adopted — the
calendar and status semantics depend on stable, tested colour relationships
that a user-derived palette would break.

Edge-to-edge with proper inset handling. Predictive back supported. Elevation
via Android shadows, matching the `flat / raised / overlay / modal` roles.

## 13.8 Accessibility

TalkBack tested on every screen in the catalog, with a documented reading
order. Every icon-only control labelled from i18n. Touch targets ≥ 48dp.
Text scales to 200% without clipping — verified specifically on the calendar
cell, the price breakdown and the KPI cards, which are where scaling breaks
first. Colour is never the only encoding. Focus order follows visual order.
Motion respects `isReduceMotionEnabled`.

## 13.9 Performance budget

| Metric | Target |
|---|---|
| Cold start to first meaningful paint | < 2.0s on a mid-tier device |
| Warm start | < 800ms |
| Tab switch | < 100ms (stacks preserved) |
| List scroll | 60fps sustained; no blank cells during fast fling |
| Calendar month render | < 16ms per frame while scrolling |
| APK/AAB download size | < 40MB base |
| Memory | < 250MB steady state |

Enforced by: FlashList with correct item typing, memoised row components with
no unstable inline props, image dimensions always known ahead of layout, Hermes
enabled, and Reanimated worklets for anything that animates during a gesture.

## 13.10 Security

Tokens in SecureStore, never AsyncStorage. Access codes and wifi passwords
encrypted at rest and excluded from logs, crash reports and screenshots
(`FLAG_SECURE` on screens showing them). Certificate pinning for API traffic.
Root/emulator signals reported but not blocking. No PAN ever touches the app —
card entry goes through the processor SDK. Biometric re-auth (`expo-local-
authentication`) gates payout methods, taxes and payment methods.

## 13.11 Testing

- **Unit** — every function in `packages/domain`: quoting, availability math,
  refund tiers, state transitions. These are shared with web, so they are
  tested once.
- **Component** — each screen's four states render correctly.
- **E2E (Maestro)** — the flows that must never break: sign up → search → book;
  host accepts a request; host edits a calendar range offline then reconnects;
  cleaner completes a checklist offline with photos; alteration; cancellation
  with refund preview.
- **Manual matrix** — smallest supported phone, a tablet, 200% text, TalkBack,
  dark mode, airplane mode, and a slow 3G profile.
