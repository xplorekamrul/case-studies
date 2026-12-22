![Ighotok case study](./assets/hero.svg)

<sub>[← CourierPro](../11-courierpro/README.md) · [All case studies](../README.md) · Case study 12 of 12</sub>

<p align="center"><img src="./assets/icon.svg" alt="Project icon" width="110"/></p>

# 💍 Ighotok

> Matrimonial platform — rich search and matching with field-level privacy

## 🎯 At a glance

| | |
|---|---|
| **Status** | Live |
| **Live** | https://www.ighotok.com |
| **Role** | Solo full-stack — architecture, build, deploy, operate |
| **Stack** | Next.js · TypeScript · Prisma · PostgreSQL · Supabase |
| **Users** | Members, families, admins |
| **Core idea** | Detailed search and matching, with equally detailed control over who sees what |
| **Hardest problem** | Rich discovery that cannot leak the fields a member chose to hide |
| **Design principle** | Privacy enforced in the query layer, not the UI — see [ADR 0001](docs/adr/0001-privacy-in-the-query-layer.md) |

---

## ⚠️ The problem

Matrimonial search is deeply personal: users want detailed filters and matching, and equally detailed control over who sees what. Privacy cannot be a settings page afterthought.

### Where the tension lives

- **Discovery wants data:** useful filters and a meaningful matching percentage need detailed profiles and preferences.
- **Trust wants restraint:** members share personal details only if they control, field by field, who can see them.
- **Families are involved:** the audience for a profile is not always only the member, which raises the stakes of every reveal.
- **Contact details are the prize:** the moment contact information is visible is the moment privacy design succeeds or fails.

### What goes wrong with the naive approach

- Hiding fields in UI code leaks them through APIs, search responses and page payloads.
- A single public/private profile switch forces members to choose between being found and being safe.
- A matching score with unexplained inputs asks for trust it has not earned.

### The design response in one line

Every read passes field-level visibility rules server-side, so hidden fields never reach the client at all.

---

## 👥 Users and personas

| Persona | Goal | What the system must guarantee |
|---|---|---|
| Member | Be discoverable on their own terms and find a suitable match | Field-level privacy controls that hold in search, profile and API alike |
| Family member | Help evaluate profiles and proposals | Access only to what the profile owner chose to reveal |
| Admin | Keep the platform safe and operable | RBAC-scoped tooling inside the same system, without weakening member privacy |

---

## 🛠️ What was built

### Discovery

- Fully customisable search
- Matching percentage between profiles
- Favourites
- Search results already filtered by each profile's visibility rules, not cleaned up afterwards

### Interaction

- Send / receive proposals
- Privacy controls per profile field
- Contact reveal positioned after mutual acceptance in the core flow, not before it

### Platform

- RBAC for member/admin capabilities
- Admin tooling included in the same system
- One privacy model shared by search, matching, proposals and admin views

---

## 🧭 Use cases

### UC-1 — Member searches with custom filters

- **Actor:** Member
- **Flow:**
  1. Sets customisable search criteria from their preferences.
  2. Receives profiles ranked with a matching percentage.
  3. Opens a profile and sees exactly the fields that member chose to reveal.
  4. Saves promising profiles to favourites.
- **Edge cases:**
  - A hidden field must not influence what the searcher can infer from results or payloads.
  - A profile that hides key fields still appears honestly, with less shown — never with placeholders that leak values.

### UC-2 — Member controls field-level privacy

- **Actor:** Member
- **Flow:**
  1. Opens privacy controls for their profile.
  2. Sets visibility per profile field.
  3. Subsequent searches, profile views and API reads honour the new rules server-side.
- **Edge cases:**
  - Tightening a rule takes effect on the next read; already-delivered screens are the member's residual risk to understand.
  - Privacy settings themselves must not reveal the hidden values they protect.

### UC-3 — Proposal through to mutual acceptance

- **Actor:** Member (sender), member (receiver)
- **Flow:**
  1. Sender sends a proposal from a profile they can see.
  2. Receiver reviews it with the sender's revealed fields only.
  3. On mutual acceptance, contact details are revealed to both sides.
- **Edge cases:**
  - A declined or ignored proposal reveals nothing further.
  - Contact reveal must require acceptance from both sides, never one.
  - Repeated unwanted proposals need a block/report path. `[Md to confirm controls]`

### UC-4 — Admin moderates within RBAC

- **Actor:** Admin
- **Flow:**
  1. Signs in with an admin role.
  2. Uses admin tooling in the same system to review and act.
  3. Member capabilities remain unavailable to admin accounts except as the role allows, and vice versa.
- **Edge cases:**
  - Admin access must not become a silent bypass of member privacy rules.
  - Sensitive admin actions should be attributable. `[Md to confirm audit logging]`

---

## 🏗️ Architecture

![Ighotok architecture](./assets/architecture.svg)

**Core flow:** Profile with visibility rules → search/match (privacy-filtered) → proposal → mutual acceptance → contact reveal

**Key entities:** Profile · Preference · Proposal · Favourite · MatchScore · VisibilityRule

### Architecture layers

| Layer | Responsibility | Notes |
|---|---|---|
| Presentation | Next.js member and admin surfaces | Renders only fields the server chose to send |
| Discovery | Customisable search and matching percentage | Ranking over privacy-filtered profiles |
| Privacy | Field-level visibility rules in the query layer | Hidden fields never reach the client |
| Interaction | Proposals, favourites, contact reveal | Reveal gated on mutual acceptance |
| Access control | RBAC for member/admin capabilities | One system, separated capabilities |
| Persistence | Prisma over PostgreSQL, with Supabase | Profiles, preferences, proposals, favourites, scores, rules |

### Why these boundaries

- Privacy lives in the query layer because every surface — search, profile, proposal, admin — reads through it.
- Matching ranks; it never decides, and its inputs can be explained to the member.
- Contact reveal is a state transition (mutual acceptance), not a field toggle someone can flip early.

---

## 🔄 Data flow, step by step

### Search and match flow

1. A member submits custom search criteria based on their preferences.
2. The query layer applies each candidate profile's `VisibilityRule` set while reading.
3. Matching percentage is computed between profiles from permitted inputs.
4. Results return with only revealed fields; hidden fields are absent, not masked in the browser.
5. The member favourites profiles or sends a proposal from the results.

### Proposal and reveal flow

1. A member sends a `Proposal` to another profile.
2. The receiver reviews the sender through the same privacy-filtered read.
3. If both sides accept, the proposal state changes to mutually accepted.
4. Only then are contact details revealed to the two members.
5. A decline ends the flow with no additional reveal.

### Privacy change flow

1. A member updates visibility for one or more profile fields.
2. The updated `VisibilityRule` records are stored.
3. Every later read — search, profile, proposal context — applies the new rules server-side.

---

## 🗃️ Key entities and data model

| Entity | Represents | Key relationships |
|---|---|---|
| `Profile` | A member's matrimonial profile | Has preferences, visibility rules, favourites and proposals |
| `Preference` | What a member is looking for | Drives customisable search and matching inputs |
| `Proposal` | One member's proposal to another | Links sender and receiver; gates contact reveal on mutual acceptance |
| `Favourite` | A saved profile | Links a member to a profile they want to revisit |
| `MatchScore` | Matching percentage between profiles | Computed from permitted profile/preference inputs; explains, never decides |
| `VisibilityRule` | Who may see one profile field | Belongs to a profile; enforced in the query layer on every read |

### Modelling notes

- Visibility is data attached to fields, so new profile fields inherit the privacy question instead of bypassing it.
- `MatchScore` inputs must respect the same visibility rules as display, or the score becomes a side channel.
- `Proposal` state is the gate for contact reveal; there is no separate "show contact" shortcut.
- Exact field-level schema details are not published in this sanitised case study.

---

## ⚔️ Engineering conflicts — and how they were resolved

### Conflict 1 — Rich search vs privacy

- **Options considered:**
  1. Filter hidden fields in UI code — quick, and leaks through every API response.
  2. Coarse public/private profiles — safe, but members must choose between discovery and control.
  3. Field-level visibility enforced in the query layer on every read.
- **Resolution:** Option 3. Visibility is enforced in the query layer; hidden fields never reach the client.
- **Trade-off accepted:** Query complexity; no leak-by-API. Slower queries must be optimised without weakening the rule.
- Recorded in [ADR 0001 — Privacy in the query layer](docs/adr/0001-privacy-in-the-query-layer.md).

### Conflict 2 — Matching score vs trust

- **Options considered:**
  1. An unexplained percentage — engaging, and quietly misleading.
  2. No score, filters only — honest, but members lose a ranking signal.
  3. A score that explains its inputs and only ranks.
- **Resolution:** Option 3. The score explains its inputs; it ranks, never decides.
- **Trade-off accepted:** Users may over-trust a number; UI copy must stay honest.

### Conflict 3 — Admin power vs member privacy

- **Options considered:**
  1. Admin sees everything by default — easy moderation, broken trust model.
  2. Admin sees nothing personal — strong privacy, weak safety tooling.
  3. RBAC-scoped admin tooling inside the same privacy model.
- **Resolution:** Option 3, as built: RBAC for member/admin capabilities, admin tooling in the same system.
- **Trade-off accepted:** Moderation workflows must be designed around bounded visibility.

---

## 🔐 Security

- **Privacy in the query layer:** Every read passes field-level visibility rules server-side; filtering in UI code is treated as a leak, not a control.
- **Contact reveal gate:** Contact details appear only after mutual acceptance of a proposal.
- **RBAC:** Member and admin capabilities are separated by role in one system.
- **Score side-channel care:** Matching inputs respect visibility rules, so a percentage cannot encode hidden fields.
- **Secrets:** Database and Supabase credentials stay in environment configuration, never in the repository or this document.
- **Data minimisation in this write-up:** No real member, family or proposal data appears here or in screenshots, and no unverified platform claims are published.

---

## 🧪 Testing

> Test counts and coverage are not published until verified: `[Md to confirm]`.

- **Privacy tests:** For each visibility setting, hidden fields are absent from search, profile and API responses — not merely unrendered.
- **Proposal tests:** Contact details stay hidden through send, view and one-sided acceptance; they appear only on mutual acceptance.
- **Matching tests:** Score inputs use only permitted fields, and the explanation matches the computation.
- **RBAC tests:** Member accounts cannot reach admin tooling; admin accounts cannot silently bypass member privacy.
- **Favourite/search tests:** Custom filters and favourites behave consistently as privacy rules change.
- **Regression habit:** Any new profile field ships with its visibility rule and a privacy test, or it does not ship.

---

## 🚀 Deployment and operations

- **Status:** Live at https://www.ighotok.com
- **Operating model:** Solo full-stack — architecture, build, deploy and operate sit with one person.
- **Data operations:** PostgreSQL via Prisma, with Supabase in the stack; profile data demands careful backup and access discipline.
- **Hosting and pipeline detail:** `[Md to confirm: provider and deploy pipeline safe to publish]`
- **Backups and restore:** `[Md to confirm: backup cadence and last restore check]`
- **Trust operations:** Privacy or proposal-abuse reports need a response path that does not expose other members' data. `[Md to confirm process]`

---

## 📡 Observability and failure handling

| Failure | Expected behaviour | Fallback |
|---|---|---|
| Privacy rule read fails | Fail closed: reveal less, never more | Member retries; no hidden field is served |
| Search query is slow under privacy rules | Results stay correct before they are fast | Optimise the query without dropping visibility checks |
| Proposal state is ambiguous | Contact details stay hidden | Resolve state explicitly before any reveal |
| Match score cannot be computed | Profiles still searchable without a score | Show filters/results honestly, no invented percentage |
| Admin action is disputed | Action is attributable to a role/account | Review through admin tooling. `[Md to confirm audit detail]` |

- **What to watch:** privacy-rule errors, proposal abuse signals, search latency and reveal-gate anomalies. `[Md to confirm: monitoring/alerting setup]`
- **Guiding rule:** when in doubt, the system shows less. A missing field is a bug; a leaked field is a breach of trust.

---

## 📊 Metrics

> Numbers are published only when verified. Placeholders stay until Md confirms them — no invented metrics, and no unverified marketing claims.

| Metric | Value |
|---|---|
| Active profiles [verified count only] | `[Md to confirm]` |
| Proposals / month | `[Md to confirm]` |
| Match acceptance rate | `[Md to confirm]` |
| Privacy-rule changes / month | `[Md to confirm]` |
| Search-to-proposal rate | `[Md to confirm]` |

---

## 📸 Screenshots

Capture checklist — sanitised screens only: demo/test data, no real names, contact details, payments or credentials. See [screenshots/README.md](screenshots/README.md).

| Screen | File | Status |
|---|---|---|
| Search | `screenshots/01.png` | To capture — sanitised, no real user data |
| Profile (privacy view) | `screenshots/02.png` | To capture — sanitised, no real user data |
| Proposals | `screenshots/03.png` | To capture — sanitised, no real user data |
| Admin | `screenshots/04.png` | To capture — sanitised, no real user data |

- [ ] Search captured with demo profiles only
- [ ] Profile privacy view uses a demo profile with test visibility rules
- [ ] Proposals screen shows demo proposals, no real members
- [ ] Admin screen shows demo data, no real member records

---

## 🗺️ Roadmap

## What I'd do next

- [Md to confirm roadmap items]
- Candidate themes to confirm with Md before publishing as commitments: proposal-abuse controls, admin audit detail, and search performance under privacy rules.

---

## 📐 Architecture decisions

- [ADR 0001 — Privacy in the query layer](docs/adr/0001-privacy-in-the-query-layer.md) — filtering in UI code leaks through APIs, so every read passes field-level visibility rules server-side; privacy is structural.

---

<sub>Production code is private. Sanitised engineering case study — architecture and decisions only, no client code or data. · [← CourierPro](../11-courierpro/README.md) · [All case studies](../README.md)</sub>
