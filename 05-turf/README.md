![Turf case study](./assets/hero.svg)

<sub>[← micro-pr](../04-micro-pr/README.md) · [All case studies](../README.md) · Case study 05 of 12 · [HRplus — Musea Foods →](../06-hrplus/README.md)</sub>

<p align="center"><img src="./assets/icon.svg" alt="Project icon" width="110"/></p>

# ⚽ Turf

> Matuail Elite Sports — football & box-cricket turf booking with manual-payment verification, waitlists and auditable cash closing

**🌐 Live:** [matuailsports.com](https://matuailsports.com/)

![Animated live booking flow](./assets/live-flow.svg)

## 🎯 At a glance

| | |
|---|---|
| **Status** | **Live** — Matuail Elite Sports, Jatrabari–Demra, Dhaka · more features in progress |
| **Role** | Solo full-stack — architecture, build, deploy, operate |
| **Stack** | Next.js · TypeScript · BullMQ · Redis · Tests |
| **Users** | Players, turf owners, counter staff |
| **Domain** | Local sports-turf slot booking and manual mobile-payment operations |
| **Core promise** | A slot is only confirmed when its payment is verified, and every money movement can be traced at closing |
| **Case-study scope** | Sanitised engineering case study — architecture and decisions only, no client code or data |


## 🌐 Live venue — verified 2026-12-23

**Matuail Elite Sports** — 9,000 sq ft (120 × 75 ft) net-enclosed artificial turf in Matuail, Dhaka. 7-a-side football and box cricket on the same slot, floodlit, open daily 6:00 AM – 12:00 AM.

- ⏱️ **90-minute slots**, priced by day/time band: ৳1,500 (Mon–Thu morning) to ৳3,300 (Fri–Sat night); Sunday flat ৳2,250
- 🔒 **15-minute slot hold** while the player pays — conflict-safe, then released
- 💳 **25% advance (min ৳500)** by bKash / Nagad / Rocket Send Money with TrxID + receipt photo; balance at the ground
- ✅ **Verification & confirmation** typically within 30 minutes, money receipt by email
- 📋 **Waitlist** — email the moment a booked slot frees up
- 🌧️ **Rain policy** — full refund or free reschedule when play is impossible
- 🏟️ **Facilities** — floodlights, changing room, washroom, drinking water, parking, seating, first aid, CCTV, free Wi-Fi
- 📚 **SEO content built in** — box-cricket rules guide, online-booking guide and pricing guide pages in Bangla

---

## ⚠️ The problem

Local turf booking runs on phone calls and manual mobile payments (bKash/Nagad/Rocket). Double-bookings, unverified payments and end-of-day cash disputes are the daily failure modes.

### Why the manual process fails

- **Availability lives in someone's head or notebook.** Two staff members can promise the same slot to two different groups.
- **Payment proof is a screenshot.** A screenshot shows that *a* payment happened; it does not by itself prove the payment was for this slot, this amount, or that it has not already been used for another booking.
- **Holds have no expiry.** A player who says "I am paying now" can block a slot indefinitely while never completing payment.
- **Cancellations are lost value.** When a confirmed group cancels, there is no ordered list of who wanted that slot next, so the slot often stays empty.
- **Closing is an argument, not a report.** Cash and mobile payments collected during the day are reconciled from memory, chat threads and notebook entries, so any mismatch becomes a dispute about who is remembering correctly.

### Constraints that shape the design

- Players already pay with bKash, Nagad and Rocket; the system must fit that habit instead of demanding a new payment method.
- Verification is a human-assisted step in this context, so the software must make verification fast, explicit and auditable rather than pretending it is fully automatic.
- Counter staff need a flow they can run during busy hours without training-heavy screens.
- Owners need end-of-day numbers they can trust without re-checking every chat thread.

---

## 👤 Users and personas

| Persona | Goal | Main frustrations today | What the system must give them |
|---|---|---|---|
| **Player / team organiser** | Book a slot, pay, and know the booking is real | Uncertainty after sending money; slot given away; no receipt | Clear slot availability, a defined payment step, confirmation and a receipt |
| **Turf owner** | Fill slots, avoid disputes, know the day's takings | Double-bookings, unverified payments, cash mismatch at closing | Verified bookings only, waitlist recovery, auditable daily closing |
| **Counter staff** | Verify payments and manage the day's slots quickly | Chat-thread archaeology, notebook conflicts, closing arguments | A verification queue, explicit booking states, a closing checklist backed by records |

---

## 🛠️ What was built

### 📅 Booking

- Slot calendar with conflict-safe reservation
- Waitlist with automatic promotion on cancellation
- Receipts for every confirmed booking
- Explicit booking states, so "requested", "held", "confirmed" and "expired" are never confused with each other
- A hold-with-expiry step: a slot being paid for is temporarily reserved, then released if verification does not complete in time
- Cancellation handling that immediately looks for the next waitlisted player instead of leaving recovery to a phone call

### 💳 Payments

- bKash / Nagad / Rocket transaction verification
- Verify → confirm state machine; unverified slots expire
- Transaction ID as the unit of verification, not the screenshot alone
- Payment proof attached to a specific booking, amount and slot, so proof cannot silently drift between bookings
- Rejection path for payments that cannot be verified, with the booking returning to a clear non-confirmed state

### 🧾 Operations

- Daily cash closing with audit trail
- Background jobs (BullMQ) for expiry, reminders, reconciliation
- Closing totals derived from booking and payment records rather than typed in from memory
- Audit events for state changes that involve money, so a later question can be answered from records
- Reminders handled as background work so a slow notification never blocks a booking request

---

## 🎬 Use cases

### 1. Player books and pays for a slot

- **Actor:** Player / team organiser
- **Precondition:** The desired slot is available on the calendar.
- **Flow:**
 1. Player picks a slot from the calendar.
 2. System places a time-limited hold so another player cannot take the slot mid-payment.
 3. Player pays by bKash, Nagad or Rocket and submits the transaction proof.
 4. Counter staff verify the transaction ID against the booking.
 5. Booking moves to confirmed and a receipt is issued.
- **Edge cases:**
 - Two players request the same slot at once — only one hold succeeds; the other sees the slot as unavailable and can join the waitlist.
 - Player submits proof for the wrong amount or wrong slot — verification fails explicitly; the booking is not confirmed by accident.
 - Player never submits proof — the hold expires and the slot returns to availability or the waitlist.

### 2. Counter staff verify a payment

- **Actor:** Counter staff
- **Precondition:** A booking is held and payment proof has been submitted.
- **Flow:**
 1. Staff open the verification queue.
 2. Staff check the transaction ID, amount and booking details together.
 3. Staff approve or reject with the decision recorded.
 4. Approval confirms the booking and issues the receipt; rejection releases or re-opens the booking according to its state.
- **Edge cases:**
 - The same transaction ID is submitted for two bookings — the second use must be detectable, not silently accepted.
 - Proof arrives after the hold expired — staff need a defined path instead of manually forcing the booking back.
 - Staff are unsure — the booking stays unconfirmed rather than being confirmed "to be safe".

### 3. Waitlisted player is promoted after a cancellation

- **Actor:** System, then waitlisted player
- **Precondition:** A confirmed booking is cancelled, or a held slot expires, and a waitlist exists for that slot.
- **Flow:**
 1. Cancellation or expiry frees the slot.
 2. System promotes the next waitlist entry in order.
 3. Promoted player gets a bounded window to pay and be verified.
 4. Confirmation and receipt follow the same verification path as a normal booking.
- **Edge cases:**
 - Promoted player does not respond in time — promotion passes to the next entry instead of stalling.
 - Several cancellations happen close together — each freed slot promotes independently without double-assigning a player.
 - Waitlist order is questioned — promotion order is recorded and explainable.

### 4. Owner closes the day

- **Actor:** Turf owner, with counter staff
- **Precondition:** The day's bookings and payments are recorded in the system.
- **Flow:**
 1. Staff run daily cash closing.
 2. System totals confirmed bookings and verified payments for the day.
 3. Any variance between expected and counted amounts is surfaced explicitly.
 4. Closing is recorded with its audit trail.
- **Edge cases:**
 - A payment was verified but the booking was later cancelled — closing must reflect the final states, not the original ones.
 - Cash counted differs from system total — the variance is recorded, not overwritten to match.
 - A booking is still in a held state at closing — it is reported as such, not counted as revenue.

### 5. Unverified slot expires

- **Actor:** System (background job)
- **Precondition:** A hold exists and verification has not completed within its window.
- **Flow:**
 1. Expiry job finds the stale hold.
 2. Booking moves to expired and the slot is released.
 3. Waitlist promotion runs if anyone is waiting.
 4. The expiry is recorded in the audit trail.
- **Edge cases:**
 - Verification completes at the same moment as expiry — exactly one outcome wins and is recorded.
 - Background worker is temporarily down — expiry happens late on recovery rather than never, and no slot is confirmed in the meantime.

---

## 🏗️ Architecture

![Turf architecture](./assets/architecture.svg)

**Core flow:** Pick slot → submit payment proof → verification → confirmed + receipt → play → cash closing → audit

### Architecture layers

| Layer | Responsibility | Notes |
|---|---|---|
| **Presentation** | Slot calendar, booking flow, verification queue, closing screens | Next.js + TypeScript; screens mirror booking states instead of inventing their own |
| **Application / domain** | Booking state machine, hold and expiry rules, waitlist promotion, closing logic | Money-related transitions are explicit and logged (see ADR 0001) |
| **Background jobs** | Expiry, reminders, reconciliation | BullMQ on Redis; jobs are retryable and must be safe to run more than once |
| **Persistence** | Venues, slots, bookings, payment verifications, waitlist entries, cash closings, audit events | Records are the source of truth for closing, not staff memory |
| **External touchpoints** | bKash / Nagad / Rocket payments made by players outside the system | The system verifies transaction proof; it does not pretend to be the payment rail |

---

## 🔄 Data flow, step by step

1. Player views the slot calendar; availability reflects confirmed bookings, active holds and expiries already processed.
2. Player selects a slot; the system attempts a conflict-safe reservation and creates a time-limited hold.
3. Player pays externally via bKash, Nagad or Rocket and submits the transaction proof against that booking.
4. Booking enters a pending-verification state; the slot remains held, not confirmed.
5. Counter staff verify the transaction ID, amount and booking together.
6. On approval, the booking transitions to confirmed and a receipt is issued to the player.
7. On rejection, the booking leaves the confirmed path explicitly and the slot handling follows the recorded state.
8. If verification never completes, the BullMQ expiry job expires the hold and releases the slot.
9. A released or cancelled slot triggers waitlist promotion in recorded order.
10. Reminder jobs run ahead of confirmed bookings without blocking booking traffic.
11. At day end, cash closing totals confirmed bookings and verified payments, surfaces variance and writes the audit trail.
12. Reconciliation jobs check records so inconsistencies are found by the system before they become disputes.

---

## 🗂️ Key entities and data model

**Key entities:** Venue · Slot · Booking · PaymentVerification · WaitlistEntry · CashClosing · AuditEvent

| Entity | Represents | Important relationships / invariants |
|---|---|---|
| **Venue** | A turf location offering bookable slots | Owns slots; closing is reported per venue/day |
| **Slot** | A bookable time window at a venue | At most one confirmed booking; holds are time-limited |
| **Booking** | A player's claim on a slot | Moves through explicit states; confirmed only after verification |
| **PaymentVerification** | The check of a bKash/Nagad/Rocket transaction against a booking | Transaction ID is checked against amount and booking; decisions are recorded |
| **WaitlistEntry** | A player's place in line for a full slot | Ordered; promotion follows recorded order |
| **CashClosing** | The end-of-day reconciliation record | Totals derive from booking/payment records; variance is stored, not hidden |
| **AuditEvent** | A recorded state change, especially around money | Append-style record used to answer later disputes |

---

## ⚔️ Engineering conflicts — and how they were resolved

| Conflict | Resolution | Trade-off accepted |
|---|---|---|
| Manual payment vs trust | No slot is confirmed on a screenshot alone; transaction ID verification gates confirmation. | Extra step for players; disputes become traceable. |
| Slot contention vs fairness | Hold-with-expiry + waitlist promotion instead of first-click-wins forever. | Held slots briefly unavailable; fewer double-bookings. |

### Conflict 1: Manual payment vs trust

- **Options considered:**
 - Confirm on screenshot upload — fastest for players, but screenshots are reusable and prove little.
 - Confirm only after staff check a chat thread — familiar, but unrecorded and impossible to audit at closing.
 - Gate confirmation on transaction ID verification recorded against the booking — one extra step, but every confirmation is explainable.
- **Resolution:** Transaction ID verification gates confirmation; the verify → confirm path is an explicit state machine and unverified slots expire.
- **Trade-off accepted:** Extra step for players; disputes become traceable.

### Conflict 2: Slot contention vs fairness

- **Options considered:**
 - First click wins forever — simple, but an unpaid click can block a slot all day.
 - No holds at all — slots stay open, but players pay for slots someone else just took.
 - Hold-with-expiry plus waitlist promotion — a bounded payment window, then the slot fairly moves on.
- **Resolution:** Holds expire, cancellations and expiries promote the waitlist in order, and every step is recorded.
- **Trade-off accepted:** Held slots are briefly unavailable; fewer double-bookings and less lost cancellation value.

### Related decision record

- [ADR 0001 — State machine for money](docs/adr/0001-state-machine-for-money.md) — booking/payment transitions are explicit, logged, and irreversible where money moved.

---

## 🔐 Security

- **Verification before confirmation:** payment proof alone never confirms a booking; a recorded verification decision does.
- **Duplicate-proof defence:** transaction IDs are checked in context so the same proof cannot silently confirm multiple bookings.
- **Role separation:** players, counter staff and owners see and do different things; verification and closing are staff/owner actions, not player actions.
- **Audit trail:** money-related transitions are logged so tampering or mistakes are detectable after the fact.
- **Sanitised case study:** no real player data, payment data or credentials appear in this document or its screenshots.
- **Secrets handling:** deployment secrets stay in environment configuration, never in the repository or case-study material.

---

## 🧪 Testing

The stack includes tests as a first-class part of the build. The areas that matter most to cover are:

- **State-machine transitions:** every legal booking/payment transition, and rejection of illegal ones (for example, confirming without verification).
- **Slot contention:** simultaneous reservation attempts produce exactly one hold.
- **Expiry and promotion:** an expired hold releases the slot and promotes the waitlist in order, including when jobs run late or twice.
- **Verification rules:** wrong amount, wrong booking and reused transaction ID cases fail explicitly.
- **Cash closing:** totals and variance are reproducible from booking and payment records.
- **Idempotency:** reminder, expiry and reconciliation jobs are safe to retry.
- Test counts, coverage and CI details:

---

## 🚀 Deployment and operations

- **Role:** solo full-stack — architecture, build, deploy, operate.
- **Runtime shape:** Next.js application with Redis-backed BullMQ workers for expiry, reminders and reconciliation.
- **Operational rule:** background workers are part of the product, not an accessory — if workers stop, holds stop expiring and fairness degrades, so worker health is an operational concern.
- **Releases:**
- **Backups and recovery:**
- **Status:** private, with more features in progress; live link.

---

## 📈 Observability and failure handling

| Failure | Expected behaviour | Why it matters |
|---|---|---|
| Background worker down | Expiry/reminder/reconciliation jobs queue and run on recovery; no booking is auto-confirmed meanwhile | Fairness degrades gracefully instead of corrupting state |
| Verification queue backs up | Bookings stay visibly pending-verification; holds still expire on schedule | Players see an honest state instead of a false confirmation |
| Duplicate transaction proof submitted | Second use is flagged at verification, not accepted silently | Prevents one payment confirming two slots |
| Closing variance found | Variance is recorded with the audit trail for follow-up | Disputes are investigated from records, not memory |
| Simultaneous slot requests | One hold wins; the other player is offered the waitlist | No double-booking under contention |

- **What to watch:** stuck pending verifications, expiring holds, waitlist promotion failures, closing variances.
- **Guiding rule:** when something fails, the system should fall back to an explicit, recorded state — never to an assumed confirmation.

---

## 📊 Metrics

> Numbers are published only when verified — no invented metrics.


---

## 📸 Screenshots

Capture sanitised screens only: demo/test data, no real names, phone numbers, payments or credentials.

| Screen | File | Status |
|---|---|---|
| Slot calendar | `screenshots/01.png` | To capture — sanitised, no real user data |
| Payment verification | `screenshots/02.png` | To capture — sanitised, no real user data |
| Waitlist | `screenshots/03.png` | To capture — sanitised, no real user data |
| Cash closing report | `screenshots/04.png` | To capture — sanitised, no real user data |

### Screenshot checklist

- [ ] Slot calendar showing available, held and confirmed states with demo data
- [ ] Payment verification queue with a demo transaction
- [ ] Waitlist view showing promotion order
- [ ] Cash closing report with demo totals and variance handling
- [ ] Confirm no real names, phone numbers, payment IDs or credentials are visible
- [ ] Use consistent width and crop browser chrome, per [screenshots/README.md](screenshots/README.md)

---

## 🗺️ Roadmap

- Further hardening based on production feedback and measured bottlenecks
- Further hardening based on production feedback and measured bottlenecks.

---

## 📐 Architecture decisions

- [ADR 0001 — State machine for money](docs/adr/0001-state-machine-for-money.md)

---

<sub>Production code is private. Sanitised engineering case study — architecture and decisions only, no client code or data. · [← micro-pr](../04-micro-pr/README.md) · [All case studies](../README.md) · [HRplus — Musea Foods →](../06-hrplus/README.md)</sub>
