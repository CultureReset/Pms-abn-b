# 02 — Data Model

Postgres. Every table has `id uuid pk default gen_random_uuid()`,
`created_at timestamptz not null default now()`, `updated_at timestamptz`.
Soft-delete via `deleted_at timestamptz` where noted. RLS on every table.

Money is **never** a float: `amount_minor bigint` + `currency char(3)`.
A row that stores money stores the currency next to it, always.

---

## A. Identity & Accounts

### `users`
Auth identity. One row per human.

| column | type | notes |
|---|---|---|
| `email` | citext unique | |
| `phone` | text | E.164, nullable until verified |
| `first_name`, `last_name` | text | |
| `avatar_url` | text | Storage key |
| `date_of_birth` | date | age gates |
| `preferred_locale` | text | FK `taxonomy_locales.code` |
| `preferred_currency` | char(3) | display only |
| `email_verified_at`, `phone_verified_at` | timestamptz | |
| `identity_verified_at` | timestamptz | drives the "Verified" badge |
| `government_id_status` | enum | `none·pending·verified·rejected` |
| `last_active_at` | timestamptz | |

### `user_profiles`
The public-facing profile — separate from `users` so PII and public data have
different RLS.

`about`, `location`, `work`, `school`, `languages_spoken text[]`,
`response_rate_pct`, `response_time_minutes`, `is_superhost bool`,
`superhost_since`, `hosting_since`.

### `identity_documents`
`user_id`, `type` (FK taxonomy), `status`, `storage_key`, `reviewed_at`,
`reviewed_by`, `rejection_reason_id`. Never exposed to any host UI.

### `organizations`
A management company. Hosts may operate solo (implicit org) or as a team.
`name`, `legal_name`, `tax_id_encrypted`, `default_currency`, `timezone`.

### `org_members`
`org_id`, `user_id`, `role` (FK `roles.key`), `invited_by`, `accepted_at`,
`status` (`invited·active·suspended·removed`).

### `roles` / `role_permissions`
Permissions are rows, not code.
`roles(key, name_i18n_key, is_system)`.
`role_permissions(role_key, permission_key, scope)` where scope is
`org·portfolio·listing`.

### `listing_collaborators`
Per-listing grants that override org role. `listing_id`, `user_id`,
`permission_set jsonb`, `expires_at`. This is how co-hosting works without
promoting anyone to org-wide access.

---

## B. Property & Listing

### `properties`
The physical asset. Distinct from the listing, because one property can be
listed as a whole home *and* as individual rooms.

`org_id`, `nickname`, `address_line1/2`, `city`, `region`, `postal_code`,
`country_code`, `lat`, `lng`, `timezone`, `property_type_id` (FK taxonomy),
`year_built`, `total_area_sqm`, `wifi_name`, `wifi_password_encrypted`,
`door_code_encrypted`, `parking_notes`.

### `listings`
The sellable unit. **This is the row the entire product orbits.**

| column | type | notes |
|---|---|---|
| `property_id`, `org_id` | uuid | |
| `title` | text | ≤ 50 chars, validated in contracts |
| `slug` | text unique | public URL |
| `summary` | text | short blurb on cards |
| `description` | text | long form, sectioned |
| `room_type_id` | uuid | entire_place · private_room · shared_room |
| `space_type_id` | uuid | FK taxonomy (house, apt, cabin, …) |
| `max_guests`, `bedrooms`, `beds`, `bathrooms` | numeric | bathrooms is `.5` capable |
| `status` | enum | `draft·in_review·listed·snoozed·unlisted·deactivated` |
| `snoozed_until` | date | |
| `instant_book` | bool | |
| `cancellation_policy_id` | uuid | FK taxonomy |
| `checkin_window_start/end`, `checkout_time` | time | |
| `min_nights`, `max_nights` | int | defaults; calendar rules can override |
| `advance_notice_hours`, `preparation_days`, `booking_window_days` | int | |
| `base_price_minor`, `currency` | bigint/char(3) | |
| `completeness_score` | int | 0–100, drives the editor progress ring |
| `search_visibility` | enum | derived: `visible·hidden_snoozed·hidden_incomplete` |
| `published_at`, `deactivated_at` | timestamptz | |

### `listing_photos`
`listing_id`, `storage_key`, `caption`, `room_id` (FK `listing_rooms`),
`sort_order`, `is_cover bool`, `width`, `height`, `blurhash`,
`ai_tags text[]`, `moderation_status`.

### `listing_rooms`
Powers the photo tour. `listing_id`, `room_type_id`, `name`, `sort_order`,
`bed_configuration jsonb` (`[{type:'king', count:1}]`).

### `listing_amenities`
Join to taxonomy — never a boolean column per amenity.
`listing_id`, `amenity_id`, `is_available bool`, `notes`, `unavailable_reason`.

### `listing_house_rules`
`listing_id`, `rule_type_id`, `is_allowed bool`, `detail`.
Covers pets, smoking, parties, children, quiet hours, extra guests.

### `listing_safety_items`
Smoke alarm, CO alarm, cameras on property, weapons, dangerous animals, pool
without gate — each a taxonomy row with a `disclosed bool` and `detail`.

### `listing_arrival_guide`
Check-in method, directions, parking, wifi, house manual, checkout
instructions, local recommendations. Each a `guide_sections` row so the guide
is composable. Released to the guest on a schedule (`release_at_hours_before`).

### `listing_translations`
`listing_id`, `locale`, `field`, `value`, `is_machine_translated`. Guest side
falls back to the source locale per field.

### `listing_channels`
Multi-channel sync. `listing_id`, `channel_key` (airbnb, vrbo, direct, …),
`external_id`, `sync_status`, `last_synced_at`, `ical_import_url`,
`ical_export_token`.

---

## C. Availability & Pricing

### `calendar_days`
One row per listing per date. The workhorse table.

`listing_id`, `date`, `is_available bool`, `price_minor`, `currency`,
`min_nights_override`, `max_nights_override`, `closed_to_arrival bool`,
`closed_to_departure bool`, `note`, `source` (`base·rule·smart·manual·import`),
`blocked_by_reservation_id`.

Primary key `(listing_id, date)`. `source` is what lets the UI honestly show
*why* a night costs what it costs — the single most requested explanation in
this domain.

### `pricing_rules`
Declarative, ordered, and evaluated server-side.
`listing_id`, `type` (`weekend·seasonal·length_of_stay·last_minute·early_bird·orphan_gap·occupancy`),
`priority`, `conditions jsonb`, `adjustment jsonb`
(`{mode:'percent'|'absolute'|'set', value}`), `starts_on`, `ends_on`,
`is_active`.

### `pricing_settings`
`listing_id`, `smart_pricing_enabled`, `min_price_minor`, `max_price_minor`,
`weekly_discount_pct`, `monthly_discount_pct`,
`cleaning_fee_minor`, `pet_fee_minor`, `extra_guest_fee_minor`,
`extra_guest_after`, `security_deposit_minor`.

### `availability_rules`
Recurring blocks: "never available Mondays", "block 2 days after checkout".
`listing_id`, `rule_type`, `params jsonb`, `is_active`.

### `blocked_dates`
Host-initiated blocks with a reason, kept separate from reservation blocks so
"why is this blocked?" is answerable. `listing_id`, `start_date`, `end_date`,
`reason_id`, `note`, `created_by`.

---

## D. Search & Discovery

### `search_queries`
Logged for analytics and for "recent searches". `user_id` (nullable),
`session_id`, `location_text`, `place_id`, `bounds geography`, `checkin`,
`checkout`, `adults`, `children`, `infants`, `pets`, `filters jsonb`,
`result_count`, `created_at`.

### `saved_searches`
Same shape, plus `name` and `alert_frequency`.

### `wishlists` / `wishlist_items`
`wishlists(user_id, name, is_private, cover_photo_url)`.
`wishlist_items(wishlist_id, listing_id, note, added_at, sort_order)`.

### `listing_search_index`
Materialised, refreshed on listing/calendar/review change. Denormalised for
speed: geography point, price range, amenity id array, rating, review count,
instant_book, capacity, badges. Search reads only this.

---

## E. Booking & Reservations

### `reservations`
**The second row the product orbits.**

| column | type | notes |
|---|---|---|
| `confirmation_code` | text unique | human-facing, e.g. `HMX3K9PQ2` |
| `listing_id`, `guest_id`, `org_id` | uuid | |
| `status` | enum | see lifecycle below |
| `checkin_date`, `checkout_date` | date | |
| `nights` | int | generated |
| `adults`,`children`,`infants`,`pets` | int | |
| `quote_id` | uuid | the frozen price breakdown |
| `total_minor`, `payout_minor`, `currency` | | |
| `booked_at`, `expires_at` | timestamptz | `expires_at` for pending requests |
| `cancelled_at`, `cancelled_by`, `cancellation_reason_id` | | |
| `source_channel` | text | direct, airbnb, vrbo |
| `guest_message` | text | the note sent with a request |
| `is_business_trip` | bool | |

**Lifecycle** — enforced as a state machine in `packages/domain`, never with
loose boolean columns:

```
inquiry ──▶ request_pending ──▶ accepted ──▶ confirmed ──▶ in_progress
                │                                              │
                ├─▶ declined                                   ▼
                └─▶ expired                                completed ──▶ reviewed
                                        cancelled_by_guest ◀──┤
                                        cancelled_by_host  ◀──┘
```

### `quotes`
An immutable price calculation. Reservations reference one; it is never
recomputed after booking, so a fee change tomorrow cannot alter yesterday's
booking.

`listing_id`, `checkin`, `checkout`, `guests jsonb`, `currency`,
`line_items jsonb[]` (each `{code, label_key, amount_minor, kind}` where kind is
`nightly·discount·fee·tax·credit`), `subtotal_minor`, `guest_total_minor`,
`host_payout_minor`, `platform_fee_minor`, `expires_at`.

### `reservation_guests`
Additional named guests. `reservation_id`, `name`, `email`, `is_primary`.

### `reservation_alterations`
Change requests. `reservation_id`, `requested_by`, `new_checkin`,
`new_checkout`, `new_guests`, `new_quote_id`, `status`, `responded_at`.

### `cancellation_policies` (taxonomy)
`key`, `name_i18n_key`, `rules jsonb` — a tiered refund schedule
(`[{until_hours_before: 48, refund_pct: 100}, …]`), evaluated by domain logic.

---

## F. Messaging

### `threads`
`listing_id` (nullable), `reservation_id` (nullable), `type`
(`guest·support·cohost·system`), `subject`, `last_message_at`,
`status` (`open·archived·spam`), `is_starred`, `assigned_to_user_id`.

### `thread_participants`
`thread_id`, `user_id`, `role_in_thread`, `last_read_at`, `is_muted`.
Unread counts derive from `last_read_at` — never a stored counter.

### `messages`
`thread_id`, `sender_id` (null = system), `body`, `body_translated jsonb`,
`attachments jsonb[]`, `sent_at`, `edited_at`,
`kind` (`text·system_event·automated·template`), `template_id`,
`delivery_status`.

### `message_templates`
Saved replies. `org_id`, `name`, `body`, `shortcode`, `variables text[]`,
`usage_count`.

### `scheduled_messages`
Automation. `org_id`, `listing_ids uuid[]`, `name`, `template_id`,
`trigger` (`booking_confirmed·checkin_minus_days·checkin_day·checkout_minus_day·checkout_day·after_checkout`),
`offset_hours`, `send_time_local`, `is_active`, `conditions jsonb`.

### `message_sends`
Audit of every automated send: `scheduled_message_id`, `reservation_id`,
`sent_at`, `status`, `error`.

---

## G. Money

### `payments`
Guest-side charges. `reservation_id`, `amount_minor`, `currency`,
`processor`, `processor_ref`, `status`
(`authorized·captured·failed·refunded·partially_refunded`), `captured_at`,
`payment_method_snapshot jsonb`.

### `payouts`
Host-side disbursements. `org_id`, `reservation_id` (nullable for adjustments),
`amount_minor`, `currency`, `status` (`scheduled·in_transit·paid·failed·on_hold`),
`scheduled_for`, `paid_at`, `payout_method_id`, `failure_reason`.

### `payout_methods`
`org_id`, `type` (`bank·paypal·payoneer`), `last4`, `currency`, `country`,
`is_default`, `verified_at`, `processor_token` (never returned to client).

### `transactions`
The unified ledger every financial screen reads. One row per money event.
`org_id`, `listing_id`, `reservation_id`, `type`
(`booking·adjustment·resolution·refund·payout·fee·tax_withheld`),
`gross_minor`, `fee_minor`, `net_minor`, `currency`, `occurred_on`,
`payout_id`, `description`.

### `resolutions`
Damage claims and extra charges. `reservation_id`, `initiated_by`, `type`,
`amount_minor`, `description`, `evidence jsonb[]`, `status`, `resolved_at`.

### `tax_documents`
`org_id`, `tax_year`, `form_type`, `storage_key`, `issued_at`.

### `taxes`
`listing_id` or `jurisdiction`, `tax_type`, `rate_pct` or `flat_minor`,
`is_collected_by_platform`, `registration_number`.

---

## H. Reviews & Reputation

### `reviews`
`reservation_id`, `author_id`, `subject_type` (`listing·guest`),
`subject_id`, `public_comment`, `private_note`, `overall_rating`,
`submitted_at`, `published_at`, `is_hidden`, `hidden_reason`.

Double-blind: `published_at` is set only when both parties submit or the
14-day window closes.

### `review_category_ratings`
`review_id`, `category_id` (FK taxonomy: cleanliness, accuracy, check-in,
communication, location, value), `rating`.

### `review_responses`
`review_id`, `author_id`, `body`, `submitted_at`. One per review.

### `host_performance_snapshots`
Nightly rollup so dashboards never aggregate at read time.
`org_id`, `listing_id`, `as_of_date`, `response_rate_pct`,
`response_time_minutes`, `acceptance_rate_pct`, `cancellation_rate_pct`,
`overall_rating`, `review_count`, `occupancy_pct`, `adr_minor`, `revpar_minor`,
`is_superhost_eligible`, `superhost_criteria jsonb`.

---

## I. Operations

### `tasks`
Turnovers, maintenance, inspections.
`org_id`, `listing_id`, `reservation_id`, `type_id`, `title`, `description`,
`status` (`todo·scheduled·in_progress·blocked·done·cancelled`),
`priority`, `assignee_id`, `due_at`, `completed_at`, `auto_generated bool`,
`recurrence jsonb`, `cost_minor`.

### `task_checklist_items`
`task_id`, `label`, `is_required`, `requires_photo`, `is_done`,
`photo_storage_key`, `completed_at`, `completed_by`.

### `task_rules`
Automation: "create a cleaning task at every checkout".
`org_id`, `listing_ids uuid[]`, `trigger`, `offset_hours`, `task_template jsonb`,
`default_assignee_id`, `is_active`.

### `inventory_items` / `supply_logs`
Consumables per property, restock thresholds, and who logged what.

---

## J. Platform & System

### `taxonomy_*`
`taxonomy_amenities`, `taxonomy_property_types`, `taxonomy_room_types`,
`taxonomy_house_rule_types`, `taxonomy_safety_items`,
`taxonomy_cancellation_policies`, `taxonomy_review_categories`,
`taxonomy_task_types`, `taxonomy_block_reasons`, `taxonomy_locales`,
`taxonomy_currencies`.

Common shape: `key`, `name_i18n_key`, `description_i18n_key`, `icon`,
`group`, `sort_order`, `is_active`, `metadata jsonb`.

### `feature_flags` / `org_capabilities`
`feature_flags(key, description, default_enabled, rollout jsonb)`.
`org_capabilities(org_id, capability_key, enabled, limits jsonb)`.

### `notifications`
`user_id`, `type`, `title_i18n_key`, `body_params jsonb`, `deep_link`,
`read_at`, `channel` (`in_app·push·email·sms`), `priority`.

### `notification_preferences`
`user_id`, `type`, `channel`, `enabled`. Matrix, not booleans on the user row.

### `audit_log`
`actor_id`, `org_id`, `action`, `resource_type`, `resource_id`,
`before jsonb`, `after jsonb`, `ip`, `user_agent`, `occurred_at`.
Every write that touches money, availability or permissions lands here.

### `webhook_events` / `sync_jobs`
Inbound channel events and outbound sync state, with retry counters.

---

## K. Relationship summary

```
organizations ─┬─ org_members ── users ── user_profiles
               │                    │
               ├─ properties ── listings ─┬─ listing_photos / rooms / amenities
               │                          ├─ calendar_days ── pricing_rules
               │                          ├─ listing_channels
               │                          └─ listing_search_index
               │                                    │
               ├─ tasks ── task_checklist_items     │  (search reads this)
               │                                    ▼
               └─ transactions ── payouts    reservations ─┬─ quotes
                                                  │        ├─ payments
                                                  │        ├─ reviews
                                                  │        └─ alterations
                                                  └─ threads ── messages
```
