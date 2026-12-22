![School Management case study](./assets/hero.svg)

<sub>[← Obokash](../09-obokash/README.md) · [All case studies](../README.md) · Case study 10 of 12 · [CourierPro →](../11-courierpro/README.md)</sub>

<p align="center"><img src="./assets/icon.svg" alt="Project icon" width="110"/></p>

# 🏫 School Management

> Virtual school platform — live classes, AI assistance and payments in one system

## 🎯 At a glance

| | |
|---|---|
| **Status** | Built · not live yet |
| **Live** | [Not live yet] |
| **Role** | Solo full-stack — architecture, build, deploy, operate |
| **Stack** | Next.js · TypeScript · Genkit (AI) · LiveKit · Socket.IO · Prisma |
| **Users** | Students, teachers, school admins |
| **Core idea** | One system for the daily school loop — timetable, live class, follow-up and payment — instead of stitched-together tools |
| **Hardest problem** | Live-class reliability without building WebRTC infrastructure |
| **Design principle** | Buy realtime, build the school — see [ADR 0001](docs/adr/0001-buy-realtime-build-the-school.md) |

---

## ⚠️ The problem

Schools moving online stitch together video, chat, payments and timetables from separate tools; students and teachers pay the integration cost every day.

### Where the stitching hurts

- **Identity is repeated:** the same student exists separately in the video tool, the chat tool and the payment tool.
- **The timetable lives apart from the class:** a schedule change does not reach the room, the chat or the reminder.
- **Payments are reconciled by hand:** who paid, who attended and who may join are three different questions in three systems.
- **Support has no single answer:** when a class goes wrong, nobody can see schedule, presence and payment state together.

### What goes wrong with the naive approach

- Building video from scratch turns a school product into a WebRTC infrastructure company.
- Bolting AI onto the critical path means an AI outage becomes a cancelled class.
- Shipping every feature at once delays the one loop that must work daily: schedule → class → payment.

### The design response in one line

Own the school domain — classes, sessions, enrolments, payments, roles — and rent the hard realtime media layer from LiveKit.

---

## 👥 Users and personas

| Persona | Goal | What the system must guarantee |
|---|---|---|
| Student | See the timetable, join the right live class, get help after it | One login, one schedule, a class that connects |
| Teacher | Run the session, talk to the class, follow up | Video and chat in the same place as the class record |
| School admin | Schedule classes, manage enrolment and payments | Role-based oversight without touching every class |

---

## 🛠️ What was built

### Live learning

- LiveKit video classrooms
- Socket.IO realtime chat/presence
- Calendar and class scheduling
- The timetable is the entry point: a scheduled session leads into its live room and chat

### AI assistance

- Genkit-powered AI features `[Md to confirm scope]`
- Positioned as assistance around the class — follow-up, not a gate in front of joining
- Exact AI feature scope stays marked unconfirmed in this case study until Md verifies it

### Operations

- Payments integration
- Role-based dashboards for student/teacher/admin
- Enrolment, session and payment records held in one data model, so admin questions have one place to look

---

## 🧭 Use cases

### UC-1 — Student joins a scheduled live class

- **Actor:** Student
- **Flow:**
  1. Opens the timetable and finds the scheduled session.
  2. Joins the LiveKit video classroom for that session.
  3. Uses Socket.IO chat/presence alongside the video.
  4. After class, AI-assisted follow-up is available without having blocked the join.
- **Edge cases:**
  - A student who is not enrolled in the class must not enter its room.
  - A dropped connection should rejoin the same session, not create a duplicate presence.
  - If AI assistance is unavailable, the class itself still runs.

### UC-2 — Teacher runs a session

- **Actor:** Teacher
- **Flow:**
  1. Opens the scheduled session from the calendar.
  2. Starts the live class and teaches over video.
  3. Follows chat and presence while teaching.
  4. Ends the session; attendance/payment records remain attached to it.
- **Edge cases:**
  - Late joiners enter the running session rather than a new room.
  - Chat noise must be manageable without ending the class. `[Md to confirm moderation controls]`

### UC-3 — Admin schedules classes and checks payments

- **Actor:** School admin
- **Flow:**
  1. Creates classes and schedules sessions on the calendar.
  2. Manages enrolments for students and teachers.
  3. Reviews payment state against enrolment in the admin dashboard.
- **Edge cases:**
  - A rescheduled session must move its room, chat and reminders together.
  - A failed or pending payment must be visible as such, never shown as paid.

### UC-4 — Student pays for enrolment

- **Actor:** Student (or guardian, if Md confirms that flow)
- **Flow:**
  1. Chooses the class/enrolment to pay for.
  2. Completes payment through the payments integration.
  3. The payment record attaches to the enrolment for admin review.
- **Edge cases:**
  - A payment that fails mid-flow leaves the enrolment unpaid and retryable, not half-enrolled.
  - Duplicate payment attempts must not double-charge or double-enrol. `[Md to confirm idempotency handling]`

---

## 🏗️ Architecture

![School Management architecture](./assets/architecture.svg)

**Core flow:** Timetable → live class (video + chat) → AI-assisted follow-up → payment/attendance records

**Key entities:** School · Class · Session · Enrollment · Payment · AiInteraction

### Architecture layers

| Layer | Responsibility | Notes |
|---|---|---|
| Presentation | Next.js role-based dashboards | Student, teacher and admin see different surfaces over one model |
| Scheduling | Calendar and class scheduling | The timetable anchors sessions, rooms and chat |
| Live media | LiveKit video classrooms | Managed WebRTC; reliability bought, not built |
| Realtime messaging | Socket.IO chat/presence | Presence and chat beside the video |
| AI assistance | Genkit-powered features | Assists around the class; never blocks joining |
| Persistence | Prisma data layer | Schools, classes, sessions, enrolments, payments, AI interactions |
| Payments | Payments integration | Payment state tied to enrolment records |

### Why these boundaries

- Media is the layer most likely to fail in ways a solo builder cannot debug live, so it is the layer that is bought.
- Chat/presence is kept in-house over Socket.IO because it must agree with enrolment and session state.
- AI sits behind the class loop, so its failure degrades follow-up quality, not class availability.

---

## 🔄 Data flow, step by step

### Class-day flow

1. An admin schedules a `Session` for a `Class` on the calendar.
2. Enrolled students and the teacher see the session on their timetable.
3. At class time, participants join the LiveKit room for that session.
4. Socket.IO carries chat and presence for the same session.
5. After the session, AI-assisted follow-up runs through Genkit and is recorded as an `AiInteraction`.
6. Attendance and payment records stay attached to the session/enrolment for admin review.

### Enrolment and payment flow

1. A student enrols in a class, creating an `Enrollment`.
2. Payment is taken through the payments integration.
3. The resulting `Payment` record is linked to the enrolment.
4. Admin dashboards read enrolment and payment state together — no cross-tool reconciliation.

### AI assistance flow

1. A follow-up request is made after or around a class.
2. The Genkit-powered feature processes it.
3. The interaction is stored, so its output can be reviewed rather than trusted blindly.
4. If the AI step fails, the class record is unaffected and the step can be retried.

---

## 🗃️ Key entities and data model

| Entity | Represents | Key relationships |
|---|---|---|
| `School` | The institution running classes | Has classes, students, teachers and admins |
| `Class` | A course/group that meets repeatedly | Has sessions and enrolments |
| `Session` | One scheduled meeting of a class | Has a live room, chat and attendance |
| `Enrollment` | A student's place in a class | Links student, class and payment state |
| `Payment` | One payment against an enrolment | Belongs to an enrolment; state must be explicit |
| `AiInteraction` | One AI-assisted follow-up | Belongs to a session/student context; reviewable after the fact |

### Modelling notes

- `Session` is the join point of timetable, video room, chat and attendance — the integration the product exists to provide.
- Payment state hangs off `Enrollment`, so "may this student join?" and "has this student paid?" are answerable together.
- AI output is stored as data (`AiInteraction`), not treated as ephemeral truth.
- Exact field-level schema details are not published in this sanitised case study.

---

## ⚔️ Engineering conflicts — and how they were resolved

### Conflict 1 — Live class quality vs scale

- **Options considered:**
  1. Hand-rolled WebRTC — full control, and a full-time infrastructure burden.
  2. Send classes to an external meeting tool — fast, but identity, timetable and attendance split again.
  3. Managed realtime with LiveKit, own code for the school domain.
- **Resolution:** Option 3. Managed realtime (LiveKit) instead of hand-rolled WebRTC; async fallback for recordings/materials.
- **Trade-off accepted:** Vendor dependency; reliability bought, not built. Per-minute cost must be modelled.
- Recorded in [ADR 0001 — Buy realtime, build the school](docs/adr/0001-buy-realtime-build-the-school.md).

### Conflict 2 — Feature breadth vs launch focus

- **Options considered:**
  1. Build video, chat, AI, payments and every dashboard feature before launch.
  2. Launch with video only and add operations later.
  3. Core loop first — schedule → class → payment — with AI assisting around it.
- **Resolution:** Option 3. The core loop comes first; AI assists, never blocks class.
- **Trade-off accepted:** Some features wait; the daily loop works.

### Conflict 3 — AI helpfulness vs AI on the critical path

- **Options considered:**
  1. AI gates joining or progressing — impressive demo, fragile school day.
  2. No AI at all — simpler, loses the assistance differentiator.
  3. AI as stored, reviewable follow-up around the class.
- **Resolution:** Option 3, as built: `AiInteraction` records keep AI output inspectable and optional.
- **Trade-off accepted:** AI value arrives after class rather than during it, in exchange for classes that always connect.

---

## 🔐 Security

- **Role-based access:** Student, teacher and admin dashboards are separated by role; a student must not reach admin or another class's room.
- **Room access:** Joining a live session should require enrolment in that class, checked server-side. `[Md to confirm token/room-access detail safe to publish]`
- **Payment safety:** Payment state is explicit (paid / pending / failed) and never inferred from a redirect alone.
- **AI data care:** AI interactions are stored records, so what was sent and returned can be reviewed; student data sent to AI features needs a defined boundary. `[Md to confirm]`
- **Secrets:** LiveKit, AI and payment credentials stay in environment configuration, never in the repository or this document.
- **Data minimisation in this write-up:** No real student, teacher or payment data appears here or in screenshots.

---

## 🧪 Testing

> Test counts and coverage are not published until verified: `[Md to confirm]`. The platform is not live yet, so load figures are pre-launch checks, not production claims.

- **Scheduling tests:** A session appears on the right timetables for enrolled students and its teacher only.
- **Access tests:** A non-enrolled student cannot join a session's room or chat.
- **Realtime tests:** Presence and chat agree with session membership across join, leave and reconnect.
- **Payment tests:** Failed, pending and successful payments leave enrolment state correct and retryable.
- **AI failure tests:** With AI assistance unavailable, scheduling, joining and payment still work end to end.
- **Pre-launch load check:** Concurrent-student behaviour is measured before any capacity number is published. `[Md to confirm]`

---

## 🚀 Deployment and operations

- **Status:** Built · not live yet — there is no public URL to link.
- **Operating model:** Solo full-stack — architecture, build, deploy and operate sit with one person.
- **Vendor operations:** LiveKit media, Genkit AI and the payments provider each need keys, quotas and cost monitoring before launch.
- **Cost watch:** Per-minute realtime cost is the operating number to model first, per ADR 0001. `[Md to confirm cost model]`
- **Hosting and pipeline detail:** `[Md to confirm: provider and deploy pipeline safe to publish]`
- **Launch gate:** Timetable → class → payment loop verified end to end, with AI failure and payment failure both rehearsed.

---

## 📡 Observability and failure handling

| Failure | Expected behaviour | Fallback |
|---|---|---|
| LiveKit room fails to connect | Clear error, session record intact | Async fallback: recordings/materials path |
| Chat/presence disconnects | Video continues; presence re-syncs on reconnect | Student rejoins the same session |
| AI assistance fails | Class unaffected; follow-up marked unavailable | Retry the AI step later |
| Payment fails mid-flow | Enrolment stays unpaid and retryable | Student retries; admin sees true state |
| Session rescheduled | Room, chat and timetable move together | Admin verifies the new slot before class time |

- **What to watch at launch:** join success rate, chat reconnects, payment failures and AI errors. `[Md to confirm: monitoring/alerting setup]`
- **Guiding rule:** a failure in assistance or messaging must never become a cancelled class.

---

## 📊 Metrics

> Numbers are published only when verified. Placeholders stay until Md confirms them — no invented metrics. All figures below are post-launch only.

| Metric | Value |
|---|---|
| Classes run / week [post-launch] | `[Md to confirm]` |
| Concurrent students | `[Md to confirm]` |
| Payment success rate | `[Md to confirm]` |
| Class join success rate | `[Md to confirm]` |
| AI follow-up usage | `[Md to confirm]` |

---

## 📸 Screenshots

Capture checklist — sanitised screens only: demo/test data, no real names, contact details, payments or credentials. See [screenshots/README.md](screenshots/README.md).

| Screen | File | Status |
|---|---|---|
| Classroom | `screenshots/01.png` | To capture — sanitised, no real user data |
| Timetable | `screenshots/02.png` | To capture — sanitised, no real user data |
| Teacher dashboard | `screenshots/03.png` | To capture — sanitised, no real user data |
| Payments | `screenshots/04.png` | To capture — sanitised, no real user data |

- [ ] Classroom captured with test participants only
- [ ] Timetable shows demo classes, no real student names
- [ ] Teacher dashboard uses a demo teacher account
- [ ] Payments screen shows test-mode data only

---

## 🗺️ Roadmap

## What I'd do next

- [Md to confirm roadmap items]
- Candidate themes to confirm with Md before publishing as commitments: launch readiness checks, confirmed AI feature scope, and async recordings/materials depth.

---

## 📐 Architecture decisions

- [ADR 0001 — Buy realtime, build the school](docs/adr/0001-buy-realtime-build-the-school.md) — WebRTC infrastructure is a company, not a feature; LiveKit carries media while own code carries pedagogy and operations.

---

<sub>Production code is private. Sanitised engineering case study — architecture and decisions only, no client code or data. · [← Obokash](../09-obokash/README.md) · [All case studies](../README.md) · [CourierPro →](../11-courierpro/README.md)</sub>
