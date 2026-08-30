# 14 — Shipping to Google Play

Everything between "the app works" and "the app is downloadable". This is where
most first releases lose weeks, so it is specified rather than discovered.

## 14.1 Build configuration

| Item | Value |
|---|---|
| `applicationId` | `com.{org}.pmsabn` — permanent; it can never be changed after first publish |
| `minSdkVersion` | 24 (Android 7.0) — covers >98% of active devices |
| `targetSdkVersion` | The current Play requirement; Play enforces a rising floor annually and rejects uploads below it |
| `compileSdkVersion` | Latest stable |
| Format | **Android App Bundle (.aab)**. APKs are not accepted for new apps |
| ABI/density/language splits | Enabled via the bundle — this is most of the download-size win |
| `versionCode` | Monotonic integer, CI-incremented, never reused |
| `versionName` | Semver, human-facing |

**Build pipeline:** EAS Build with three profiles — `development` (dev client),
`preview` (internal distribution), `production` (store-signed AAB). CI runs
typecheck, lint, unit tests and a Maestro smoke suite before any production
build.

## 14.2 Signing

Use **Play App Signing**. Generate an upload key, enrol, and let Google hold
the app signing key.

- Back up the upload keystore and its passwords in the org's secret manager.
  Losing it is recoverable (Google can reset it); losing a self-managed app
  signing key is not.
- Record **both** SHA-256 fingerprints — upload and Play signing — because App
  Links (`assetlinks.json`) and any Google API keys must list the Play signing
  fingerprint, not just the upload one. This is the single most common cause of
  "deep links work in testing and break in production".

## 14.3 Release tracks

```
Internal testing  ──▶  Closed (alpha)  ──▶  Open (beta)  ──▶  Production
  ≤100 testers          named groups        public opt-in      staged rollout
  minutes to review     ~1 day              ~1 day             1→5→20→50→100%
```

**Staged rollout is mandatory for this app**, because a bad release can block a
host from accepting a booking. Halt criteria, checked at each stage: crash-free
sessions < 99.5%, ANR rate > 0.47%, a spike in payment or booking errors, or a
rating drop. Play supports halting and resuming a rollout without a new
version.

**Pre-launch report** runs automatically on real devices for every upload —
treat its crashes, accessibility findings and screenshots as blocking.

## 14.4 New-app testing requirement

Personal developer accounts created recently must run a **closed test with at
least 12 testers opted in for 14 continuous days** before applying for
production access. Organisation accounts are exempt, but the internal→closed→
open ladder is still the right path. Plan for this: it is a two-week calendar
item, not an engineering task, and it is the most common cause of a missed
launch date.

## 14.5 Store listing

| Asset | Spec |
|---|---|
| App name | ≤ 30 characters |
| Short description | ≤ 80 characters — this is what appears in search results |
| Full description | ≤ 4000 characters; lead with the host value proposition |
| App icon | 512×512 PNG, 32-bit, no alpha |
| Feature graphic | 1024×500 PNG/JPG — shown at the top of the listing |
| Phone screenshots | 2–8, min 320px, max 3840px, 16:9 or 9:16 |
| Tablet screenshots | 7" and 10" sets, strongly recommended |
| Promo video | Optional YouTube URL |
| Category | Travel & Local (primary); House & Home is the alternative |
| Content rating | Complete the IARC questionnaire — user-generated content and messaging must be declared |
| Contact | Email, website, and a **privacy policy URL that is live before submission** |

**Screenshot plan** — eight, in narrative order, each with a caption overlay:
Today action queue · Calendar with pricing · Listing editor · Inbox with a
booking request · Insights · Earnings · Guest search · Trip with arrival guide.
Localise the set for every launch locale.

## 14.6 Data safety declaration

Play requires a per-data-type declaration that must match actual app
behaviour — mismatches are a common rejection and a policy violation.

| Data type | Collected | Shared | Purpose | Optional |
|---|---|---|---|---|
| Name, email, phone | Yes | No | Account, bookings, support | No |
| Government ID | Yes | With verification processor | Identity verification | Yes |
| Approximate location | Yes | No | Search relevance | Yes |
| Precise location | Yes | No | Task completion verification | Yes |
| Photos | Yes | No | Listings, tasks, messages | Yes |
| Payment info | Yes | With payment processor | Transactions | No |
| Messages | Yes | No | Guest–host communication | No |
| Crash logs, diagnostics | Yes | With Sentry | Stability | Yes |

Also declare: data is **encrypted in transit**, users **can request deletion**
in-app, and the account-deletion flow must be reachable both in-app and via a
public web URL — the web URL is a hard requirement, not an option.

## 14.7 Policy compliance checklist

- **Account deletion** — in-app and via a public URL, deleting or anonymising
  all personal data.
- **Permissions** — each declared permission must have a visible in-app
  justification. Remove any permission a library pulls in that the app does not
  use; audit the merged manifest, because transitive permissions are invisible
  until a rejection.
- **Financial features** — the app facilitates payments but is not a payment
  app; card handling is delegated to the processor SDK, which keeps it out of
  the restricted-financial-services category.
- **User-generated content** — listings, reviews and messages require a
  reporting mechanism, a blocking mechanism, and a published moderation policy.
  All three exist (docs 09 §9.7, 03, 04) and must be reachable from within the
  app.
- **Target audience** — 18+; do not appeal to children; declare accordingly.
- **Ads** — none. Declare "no ads" and keep it true.
- **Foreground services** — only for photo upload, with a type declaration and
  a user-visible notification.
- **Accessibility** — the pre-launch report's findings must be resolved.

## 14.8 Release checklist

**Before every production release:**

1. Version code incremented; release notes written per locale.
2. Full test suite and Maestro E2E green.
3. Pre-launch report clean on the candidate build.
4. Data safety form still accurate for anything the release changed.
5. Sentry release created and source maps uploaded.
6. Feature flags for anything new set to 0% — ship the code dark, enable it
   separately. This decouples release risk from feature risk, and it is what
   lets a staged rollout be halted without reverting a feature.
7. Minimum-supported-version config checked (SYS-13 force update).
8. Staged rollout started at 5%.

**After:** watch crash-free rate, ANR rate, booking and payment error rates,
and store reviews for 24 hours before advancing each stage.

## 14.9 Post-launch operations

- **Reviews** — respond to every 1–2 star review within 48 hours; Play surfaces
  responses publicly and it measurably affects rating recovery.
- **Vitals** — Android vitals thresholds (crash rate, ANR, excessive wakeups,
  slow rendering) affect store ranking. Treat a threshold breach as a P1.
- **Cadence** — a production release every two weeks, with a hotfix lane that
  can reach production in under four hours through an expedited review request.
- **Deprecations** — Play raises the `targetSdkVersion` floor annually; put the
  upgrade on the roadmap before the deadline, not after the warning email.
