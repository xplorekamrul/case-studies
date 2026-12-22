![CourierPro case study](./assets/hero.svg)

<sub>[← School Management](../10-school-management/README.md) · [All case studies](../README.md) · Case study 11 of 12 · [Ighotok →](../12-ighotok/README.md)</sub>

<p align="center"><img src="./assets/icon.svg" alt="Project icon" width="110"/></p>

# 🚚 CourierPro

> Realtime courier logistics — GPS, QR handoffs and three role dashboards

## 🎯 At a glance

| | |
|---|---|
| **Status** | Live demo |
| **Live** | https://courier-pro-self.vercel.app/ |
| **Role** | Solo full-stack — architecture, build, deploy, operate |
| **Stack** | Next.js · TypeScript · Socket.IO · Google Maps · MongoDB |
| **Users** | Customers, delivery agents, operations admins |
| **Core idea** | Parcel state is realtime and every handoff is scannable, so nobody has to guess where a parcel is |
| **Hardest problem** | Realtime speed without phantom statuses when connections drop |
| **Design principle** | The database is truth; socket events only notify — see [ADR 0001](docs/adr/0001-db-is-truth-events-notify.md) |

---

## ⚠️ The problem

Courier operations fail on stale status: customers call, agents guess, admins reconcile at night. CourierPro makes parcel state realtime and every handoff scannable.

### Where stale status hurts

- **Customers** cannot tell whether a parcel is moving, waiting or lost, so they call.
- **Agents** work from memory or paper when handoffs are not recorded at the moment they happen.
- **Admins** reconcile the day after it ends, when a missing parcel is already a complaint.
- **Everyone** sees a different version of the truth when each role keeps its own notes.

### What goes wrong with the naive approach

- Socket-only state evaporates on disconnect: the screen was live, the record is gone.
- Status typed in later is status invented later; handoffs need to be captured where they occur.
- Per-role notification logic drifts until the customer, agent and admin dashboards disagree.

### The design response in one line

Persist every parcel event first, broadcast it second, and let every dashboard read the same event model.

---

## 👥 Users and personas

| Persona | Goal | What the system must guarantee |
|---|---|---|
| Customer | Know where the parcel is without calling | Live status and map position that match operations' view |
| Delivery agent | Pick up, move and hand over parcels efficiently | QR scan at every handoff, a route view, no paperwork memory |
| Operations admin | See the whole network and intervene early | One dashboard over parcels, agents, hubs and exceptions |

---

## 🛠️ What was built

### Tracking

- Live GPS tracking on Google Maps
- Realtime status via Socket.IO
- A customer tracking view fed by the same events operations sees

### Operations

- QR scan at every handoff
- Route optimisation support
- Admin / agent / customer dashboards — three role surfaces over one parcel state

### Reporting

- PDF / CSV exports
- Notification state kept consistent across roles
- Reports drawn from stored tracking events, so an export matches what the dashboards showed

---

## 🧭 Use cases

### UC-1 — Customer tracks a parcel live

- **Actor:** Customer
- **Flow:**
  1. Opens the customer tracking view for the parcel.
  2. Sees current status and live GPS position on Google Maps.
  3. Receives realtime status updates via Socket.IO as events are recorded.
- **Edge cases:**
  - On reconnect, the view re-syncs from stored state instead of trusting missed socket events.
  - A parcel with no recent GPS still shows its last recorded status honestly, not a frozen "live" claim.

### UC-2 — Agent hands over a parcel by QR scan

- **Actor:** Delivery agent
- **Flow:**
  1. Scans the parcel QR code at pickup, hub arrival or delivery.
  2. The handoff is stored as a tracking event.
  3. The event is broadcast; customer and admin dashboards update from the same record.
- **Edge cases:**
  - Scanning the same parcel twice must not create a contradictory status.
  - A scan with poor connectivity must not lose the handoff. `[Md to confirm offline/queue behaviour]`
  - An unknown or damaged QR code needs a manual fallback that still records an event.

### UC-3 — Admin runs operations and exports a report

- **Actor:** Operations admin
- **Flow:**
  1. Watches parcels, agents and hubs on the admin dashboard.
  2. Spots stuck or failed deliveries from status events.
  3. Exports PDF / CSV reporting for the period.
- **Edge cases:**
  - An export must reflect stored events, not whatever a live screen happened to show.
  - Role boundaries: an agent or customer account must not reach admin operations.

### UC-4 — Agent follows an optimised route

- **Actor:** Delivery agent
- **Flow:**
  1. Opens the assigned route with its parcels.
  2. Uses route optimisation support to order stops.
  3. Scans each parcel at handoff as stops complete, updating every dashboard.
- **Edge cases:**
  - A failed delivery is recorded as an event with a reason, not left as "in transit" forever. `[Md to confirm failure-reason model]`
  - Re-routing mid-shift must not orphan parcels already scanned onto the route.

---

## 🏗️ Architecture

![CourierPro architecture](./assets/architecture.svg)

**Core flow:** Parcel booked → QR handoffs → live GPS + status events → delivered → report/export

**Key entities:** Parcel · Agent · Hub · TrackingEvent · Route · Notification

### Architecture layers

| Layer | Responsibility | Notes |
|---|---|---|
| Presentation | Next.js admin / agent / customer dashboards | Three roles, one parcel state |
| Realtime | Socket.IO status and notification events | Events notify; they are never the only record |
| Mapping | Google Maps live GPS view | Position shown against stored parcel status |
| Application logic | Booking, handoff, route and reporting rules | QR scan is the handoff write path |
| Persistence | MongoDB | Parcels, agents, hubs, tracking events, routes, notifications |
| Reporting | PDF / CSV exports | Generated from stored events |

### Why these boundaries

- Persistence sits under realtime, not beside it: an event that was not stored did not happen.
- Dashboards are views, not owners of state, so roles cannot drift into separate truths.
- Reporting reads the same event history the live screens used, keeping exports auditable.

---

## 🔄 Data flow, step by step

### Parcel lifecycle flow

1. A parcel is booked and stored with its QR identity.
2. At each handoff — pickup, hub, out-for-delivery, delivered — the agent scans the QR code.
3. Each scan writes a `TrackingEvent` to MongoDB first.
4. Only after the write does Socket.IO broadcast the status change.
5. Customer, agent and admin dashboards update from that one event.
6. Live GPS positions render on Google Maps alongside the recorded status.
7. On delivery, the final event closes the lifecycle and feeds reporting.

### Reconnect flow

1. A dashboard loses its socket connection.
2. Events continue to be stored while it is away.
3. On reconnect, the client refetches current state, then resumes listening.
4. The screen shows stored truth, never a replayed guess.

### Reporting flow

1. An admin requests a PDF or CSV export.
2. The export is generated from stored parcels and tracking events.
3. The file therefore matches the history the dashboards displayed.

---

## 🗃️ Key entities and data model

| Entity | Represents | Key relationships |
|---|---|---|
| `Parcel` | One shipment moving through the network | Has tracking events, a route and notifications |
| `Agent` | A delivery agent | Handles parcels and routes; scans handoffs |
| `Hub` | A sorting/handover point | Parcels pass through hubs between agents |
| `TrackingEvent` | One recorded status change or handoff | Belongs to a parcel; drives every dashboard and report |
| `Route` | An agent's ordered set of stops | Contains parcels; supports route optimisation |
| `Notification` | A status alert for a role | Derived from tracking events, consistent across roles |

### Modelling notes

- `TrackingEvent` is the heart of the model: current status is the latest event, history is all of them.
- One event model drives all three dashboards, so a new status is a schema decision, not three UI patches.
- GPS position complements status; it never replaces a recorded handoff.
- Exact field-level schema details are not published in this sanitised case study.

---

## ⚔️ Engineering conflicts — and how they were resolved

### Conflict 1 — Realtime speed vs consistent state

- **Options considered:**
  1. Socket-only state — fastest to build, evaporates on disconnect.
  2. Polling the database — consistent, but status feels stale between polls.
  3. Persist first, broadcast second; clients re-sync on reconnect.
- **Resolution:** Option 3. The database is truth; socket events only notify. Clients re-sync on reconnect.
- **Trade-off accepted:** Slightly more client logic; no phantom statuses. Write latency sits on every event.
- Recorded in [ADR 0001 — DB is truth, events notify](docs/adr/0001-db-is-truth-events-notify.md).

### Conflict 2 — Notification richness vs drift

- **Options considered:**
  1. Hand-written notifications per role — rich, and guaranteed to drift apart.
  2. No notifications, dashboards only — consistent, but customers still call.
  3. One event model drives all three dashboards and their notifications.
- **Resolution:** Option 3. One event model drives all three dashboards.
- **Trade-off accepted:** New notification types are schema changes; roles never disagree.

### Conflict 3 — GPS liveness vs honest status

- **Options considered:**
  1. Show the map pin as the status — lively, and wrong when GPS stalls.
  2. Show status text only — honest, but customers want to see movement.
  3. Map and recorded status side by side, each labelled for what it is.
- **Resolution:** Option 3, as built: live GPS on Google Maps plus realtime recorded status.
- **Trade-off accepted:** Two signals to design clearly, in exchange for never faking liveness.

---

## 🔐 Security

- **Role separation:** Admin, agent and customer dashboards are distinct capabilities; a customer sees their parcel, not the network.
- **Handoff integrity:** QR scans write events, so who handled a parcel and when is a record, not a claim. `[Md to confirm scan authorisation detail]`
- **Tracking privacy:** Live location is sensitive; access to a parcel's position must be limited to its customer and operations. `[Md to confirm sharing/expiry rules]`
- **Export control:** PDF / CSV exports contain operational data and belong behind admin access.
- **Secrets:** Google Maps and database credentials stay in environment configuration, never in the repository or this document.
- **Data minimisation in this write-up:** No real customer, agent or parcel data appears here or in screenshots; the live link is a demo.

---

## 🧪 Testing

> Test counts and coverage are not published until verified: `[Md to confirm]`.

- **Event tests:** A QR handoff writes a tracking event before any broadcast is observed.
- **Reconnect tests:** A dashboard that misses events while disconnected re-syncs to stored truth.
- **Consistency tests:** Customer, agent and admin views agree on status after every event type.
- **Duplicate-scan tests:** Scanning the same handoff twice does not corrupt parcel state.
- **Export tests:** PDF / CSV output matches the stored event history for the same period.
- **Role tests:** Customer and agent accounts cannot reach admin operations or exports.

---

## 🚀 Deployment and operations

- **Status:** Live demo at https://courier-pro-self.vercel.app/
- **Operating model:** Solo full-stack — architecture, build, deploy and operate sit with one person.
- **Demo honesty:** Demo data and demo scale; production volumes are not claimed.
- **External services:** Google Maps and the realtime layer need keys, quotas and usage monitoring.
- **Hosting and pipeline detail:** `[Md to confirm: pipeline and database hosting safe to publish]`
- **Backups and restore:** `[Md to confirm: backup cadence and last restore check]`

---

## 📡 Observability and failure handling

| Failure | Expected behaviour | Fallback |
|---|---|---|
| Socket disconnect | Stored events keep accumulating | Client refetches state and resumes on reconnect |
| QR scan fails or code damaged | No silent status change | Manual fallback that still records an event |
| GPS position stalls | Last recorded status stays visible and honest | Handoff events continue to define status |
| Duplicate scan | State stays consistent | Event history shows what was recorded |
| Export generation fails | Dashboards unaffected | Retry export from stored events |

- **What to watch:** event write failures, reconnect rates, stuck parcels and export errors. `[Md to confirm: monitoring/alerting setup]`
- **Guiding rule:** the map may pause and the socket may drop, but recorded parcel truth must survive both.

---

## 📊 Metrics

> Numbers are published only when verified. Placeholders stay until Md confirms them — no invented metrics.

| Metric | Value |
|---|---|
| Parcels tracked / day | `[Md to confirm]` |
| Status update latency | `[Md to confirm]` |
| Failed delivery rate | `[Md to confirm]` |
| Handoff scan success rate | `[Md to confirm]` |
| Dashboard reconnect recovery | `[Md to confirm]` |

---

## 📸 Screenshots

Capture checklist — sanitised screens only: demo/test data, no real names, contact details, payments or credentials. See [screenshots/README.md](screenshots/README.md).

| Screen | File | Status |
|---|---|---|
| Live map | `screenshots/01.png` | To capture — sanitised, no real user data |
| Agent QR scan | `screenshots/02.png` | To capture — sanitised, no real user data |
| Admin dashboard | `screenshots/03.png` | To capture — sanitised, no real user data |
| Customer tracking | `screenshots/04.png` | To capture — sanitised, no real user data |

- [ ] Live map uses demo parcels and demo locations only
- [ ] Agent QR scan shows a demo parcel code
- [ ] Admin dashboard shows demo operations data
- [ ] Customer tracking shows a demo parcel, no real customer details

---

## 🗺️ Roadmap

## What I'd do next

- [Md to confirm roadmap items]
- Candidate themes to confirm with Md before publishing as commitments: offline scan queuing, failed-delivery reason model, and production-scale load verification.

---

## 📐 Architecture decisions

- [ADR 0001 — DB is truth, events notify](docs/adr/0001-db-is-truth-events-notify.md) — socket-only state evaporates on disconnect, so events persist first and broadcast second; reconnect means refetch and resume.

---

<sub>Production code is private. Sanitised engineering case study — architecture and decisions only, no client code or data. · [← School Management](../10-school-management/README.md) · [All case studies](../README.md) · [Ighotok →](../12-ighotok/README.md)</sub>
