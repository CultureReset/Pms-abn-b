# 09 — Admin / Operator Back-Office

A **separate surface**, not a role inside the host dashboard. It runs at
`/admin/*`, uses a distinct visual treatment (denser, cooler neutrals) so an
operator can never mistake which system they are in, and every single action it
performs is written to `audit_log` with actor, before/after, IP and reason.

**Access:** staff accounts only, behind SSO + mandatory 2FA, IP-allowlisted,
with sessions capped at 8 hours. Admin capability is never granted to a normal
`users` row — it is a separate `staff_members` table with its own role set.

## 9.0 Staff roles

| Role | May do |
|---|---|
| `support_agent` | Read accounts, read reservations, message users, issue credits up to a cap |
| `trust_safety` | Moderate listings and reviews, suspend accounts, handle escalations |
| `finance` | Refunds, payout releases, chargeback handling, ledger corrections |
| `platform_admin` | Taxonomies, fees, feature flags, staff management |
| `read_only` | Everything readable, nothing writable — for analysts and auditors |

**Two-person rule:** refunds over a configured threshold, account deletions,
fee-schedule changes and flag rollouts above 25% require a second staff
approval, recorded as `approvals(request_id, approver_id, decided_at)`.

---

## 9.1 Admin shell

Left sidebar navigation (persistent, collapsible), top bar with **global
search** (⌘K — searches users, listings, reservations, confirmation codes,
payment references, and email addresses in one index), an environment badge
(**PROD** in red / STAGING in grey — this prevents the single most damaging
category of operator error), and the acting-staff identity.

Sections: Overview · Users · Listings · Reservations · Payments · Trust &
Safety · Support · Content & Taxonomy · Configuration · Analytics · Audit.

---

## 9.2 Overview — `/admin`

Operational health, not vanity metrics. Live tiles with thresholds:
bookings today vs. 7-day average · payment failure rate · payout queue depth
and oldest item · listings awaiting moderation · open T&S cases by severity ·
support queue depth and oldest unanswered · API error rate · sync-job failures.

Each tile is a link to the filtered queue that resolves it. Tiles that breach
a threshold move to the top and take a warning treatment.

---

## 9.3 Users — `/admin/users`

**Index:** search by email, phone, name, or ID. Columns: user, signup date,
verification state, roles held (guest / host / both), listings, lifetime
bookings, lifetime GMV, risk score, status.

**Detail — tabs:**
- **Profile** — identity fields, verification states with the reviewing staff
  and timestamp, linked accounts, devices, IPs.
- **Activity** — session history, logins, password changes, notable actions.
- **Reservations** — as guest and as host.
- **Listings** — owned and co-hosted.
- **Payments** — methods (tokenised, never full numbers), charges, refunds,
  disputes.
- **Communications** — support threads and platform emails sent.
- **Notes** — internal staff notes, timestamped and attributed.

**Actions:** impersonate (read-only, banner visible to the operator, logged,
time-boxed to 30 minutes) · reset password · force sign-out all devices ·
verify or reject identity · suspend with reason and duration · ban · merge
duplicate accounts · export data (GDPR) · delete account (GDPR, two-person,
with a 30-day reversible window).

---

## 9.4 Listings — `/admin/listings`

**Moderation queue** first: listings in `in_review`, flagged by users, or
caught by automated checks. Each item shows the listing preview, the reason it
queued, the specific fields at issue, and prior decisions on that host.

Decisions: `Approve` · `Approve with required edits` (select the fields, write
the note — the host sees exactly what to fix) · `Reject` (reason from taxonomy)
· `Escalate to T&S`. Each decision is one click plus a required reason.

**Index:** filter by status, host, location, flags, quality score. Actions:
unlist · suspend · force-edit a field (with a mandatory justification) · adjust
search boost · view the full edit history from `audit_log`.

**Duplicate detection:** listings sharing an address, photo hash, or
description fingerprint are surfaced as a cluster for review.

---

## 9.5 Reservations — `/admin/reservations`

Search by confirmation code, guest, host, or listing. Detail shows everything
both parties see, side by side, plus the internal view: quote line items, the
payment and payout chain, every state transition with its actor, all messages,
and any linked cases.

**Actions:** force-cancel with a chosen refund treatment (full / policy /
custom, each requiring a reason) · override a refund amount · re-send
confirmations · re-trigger a failed payout · attach to a T&S case ·
release a held payout.

---

## 9.6 Payments & Finance — `/admin/payments`

- **Charges** — status, processor reference, retry, manual capture.
- **Refunds** — issue full, partial, or goodwill credit; over-threshold
  requires the second approval.
- **Payouts** — the queue with holds and failures, the reason for each hold,
  bulk release, and a per-payout reconciliation view.
- **Disputes / chargebacks** — case list with evidence assembly and deadlines.
- **Ledger** — the `transactions` view with a reconciliation report against the
  processor, and a variance list that must be zero at close.
- **Fee schedules** — guest and host service fee rules by market and date.
  Versioned; changing them never alters existing frozen quotes.

---

## 9.7 Trust & Safety — `/admin/trust`

Case queue by severity (`P0` safety-of-life → `P3` policy), each with SLA
timers. A case links users, listings, reservations and messages, and holds
evidence, an investigation log, and the decision.

**Actions:** suspend user or listing · remove content · issue a warning ·
refund and rebook · escalate to legal or law enforcement · add to a blocklist
(email, phone, device, payment fingerprint) · close with an outcome code.

**Review moderation:** reported reviews with the policy clause cited, and
decisions to keep, hide or remove — always with a written rationale, because
these are the decisions most often appealed.

---

## 9.8 Support — `/admin/support`

Ticket queue with assignment, SLA countdowns, macros, and the full user context
in a side rail so an agent never has to leave the ticket. Escalation paths to
T&S and Finance carry the context with them.

---

## 9.9 Content & Taxonomy — `/admin/content`

The screen that makes "nothing hard-coded" real. CRUD for every `taxonomy_*`
table: amenities, property types, room types, house-rule types, safety items,
cancellation policies, review categories, task types, block reasons, locales,
currencies.

Each row: key, i18n keys, icon, group, sort order, active flag, metadata.
**Changes are staged and published** — a diff preview shows exactly which
listings and screens are affected before anything goes live. Also here: the
category rows on the guest home, homepage merchandising, help-centre articles,
and the tips feed that Today renders.

---

## 9.10 Configuration — `/admin/config`

- **Feature flags** — key, description, rollout percentage, allowlists, kill
  switch. Every change is audited and announced to a staff channel.
- **Org capabilities** — grant or revoke professional tools per organisation.
- **Markets** — currencies, supported locales, tax rules, legal requirements
  per jurisdiction.
- **Rate limits and abuse thresholds.**
- **Staff management** — accounts, roles, 2FA enforcement, access reviews.

---

## 9.11 Analytics — `/admin/analytics`

Supply (new listings, activation rate, churn), demand (searches, conversion by
step, cancellation reasons), marketplace health (search-to-book funnel,
unfulfilled demand by market), and cohort retention. Every chart has its
underlying query visible and exportable — an analytics number a staff member
cannot trace is a number they should not act on.

---

## 9.12 Audit — `/admin/audit`

The full `audit_log`, filterable by actor, resource, action, date and IP, with
a diff viewer per entry and CSV export. Immutable and append-only; not even
`platform_admin` can delete a row.
