# 10 — Field / Cleaner App Surface

The third mode of the Android app (alongside Travelling and Hosting). It exists
because the person turning over a property is not the person managing it, must
never see financials or guest contact details, and works in stairwells,
basements and unfamiliar buildings where connectivity is unreliable.

**Design constraints that follow from that reality:**
- **Offline is the default assumption**, not a degraded state.
- **One-handed**, often while holding cleaning equipment. Large targets, bottom
  sheets, no precise gestures required for any primary action.
- **Glanceable**: the answer to "where do I go next and when" must be visible
  without navigating.
- **Minimum data exposure**: no earnings, no payouts, no guest phone numbers,
  no reservation totals. A `cleaner` role sees a listing's address, access
  instructions, and its task list — nothing more.

---

## 10.1 Navigation

Three tabs: **Schedule · Tasks · Profile**. Deliberately fewer than the host
tab set — a field worker has one job and the UI should not imply otherwise.

## 10.2 Schedule — `/field/schedule`

Default screen. An agenda grouped by day.

**Job card:** time window (derived from the reservation's checkout and the next
check-in — this is the *actual* constraint the cleaner works within), property
nickname, address line, travel time from the previous job, task type, checklist
progress, and a status chip. Colour plus icon plus text for status, never
colour alone.

**Controls:** date strip (7 days, swipeable), `Today` jump, filter by property,
and a `Navigate` action that hands off to the device's maps app.

**Critical detail:** the card shows the **gap window**, e.g. "Clean between
11:00 checkout and 15:00 check-in — 4h". A cleaner who does not know the next
arrival time cannot prioritise correctly, and this is the single most valuable
piece of information on the screen.

## 10.3 Task detail — `/field/tasks/[id]`

Scrolling screen, with a persistent bottom action bar.

1. **Header** — property nickname, address with a `Navigate` button, the time
   window, and the status control.
2. **Access** — door code, lockbox location, parking, alarm instructions, wifi.
   Each with a copy button. **Cached offline, always.**
3. **Checklist** — grouped by room. Each item: label, required flag, and an
   optional **photo requirement**. Tapping an item ticks it; a photo-required
   item opens the camera directly rather than a picker.
4. **Issues** — `Report an issue`: category (damage, missing item, maintenance,
   supplies), description, photos, severity. Creates a linked maintenance task
   and notifies the manager.
5. **Supplies** — log consumables used, flag anything below its restock
   threshold.
6. **Notes** — a comment thread with the manager. Not the guest.
7. **Complete** — enabled only when every required item is ticked and every
   required photo is captured. Completion records the timestamp and, where
   permitted, the location, which is what makes the record trustworthy for
   payment disputes.

## 10.4 Offline behaviour

This surface has the strictest offline contract in the platform.

| Data | Policy |
|---|---|
| Today's and tomorrow's jobs | Prefetched on app open and on a background schedule |
| Access codes and instructions | Always cached, encrypted at rest |
| Checklists | Fully offline-capable, including ticks and photo capture |
| Photos | Captured to local storage, queued, uploaded on reconnect with retry and backoff |
| Status changes and issue reports | Queued with idempotency keys, replayed in order |
| Completion | Allowed offline; the server timestamps receipt but records the device completion time |

The UI states the truth plainly: a persistent, non-alarming bar reads
"3 items waiting to upload" and clears itself, rather than blocking the worker
or pretending the work was not done.

## 10.5 Notifications

New job assigned · job starting in 1 hour · schedule changed (a guest extended,
so the window moved) · issue response from the manager. Each deep-links to the
task. Schedule-change notifications are high priority — a moved window is the
thing most likely to waste a field worker's trip.

## 10.6 Profile — `/field/profile`

Assigned properties, completed-job history, availability preferences,
notification settings, language, and support. No financial information appears
anywhere in this mode; where a cleaner is also paid through the platform, that
lives in a separate, explicitly granted view.
