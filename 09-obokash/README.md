![Obokash case study](./assets/hero.svg)

<sub>[← Orrery Timepieces](../08-orrery/README.md) · [All case studies](../README.md) · Case study 09 of 12 · [School Management →](../10-school-management/README.md)</sub>

<p align="center"><img src="./assets/icon.svg" alt="Project icon" width="110"/></p>

# ✈️ Obokash

> Hajj, Umrah, tours and multi-country visas — rules as data, not code

## 🎯 At a glance

| | |
|---|---|
| **Status** | Live |
| **Live** | https://work.obokash.com/ |
| **Role** | Solo full-stack — architecture, build, deploy, operate |
| **Stack** | Next.js · TypeScript · Prisma · MySQL · Zod |
| **Users** | Travellers/pilgrims, agency staff, admins |
| **Core idea** | Packages, visa requirements, page sections and forms are modelled as data the business can change, so a new season or country rule is a content change, not a rewrite |
| **Hardest problem** | Country, season and visa variation without one hard-coded page or form per variation |
| **Design principle** | Rules as data, validated at the boundary — see [ADR 0001](docs/adr/0001-rules-as-data.md) |

---

## ⚠️ The problem

Travel packages differ by country, season and visa rule; hard-coding each variation makes every season a rewrite. Obokash models packages, sections and forms as data the business can change.

### Where the variation actually lives

- **By journey type:** Hajj, Umrah, tours and visa services each need different information presented in a different order.
- **By country:** visa requirements are per-country, so the same service shell carries different requirement lists.
- **By season:** package details change with the season, while the underlying page structure stays recognisable.
- **By form:** the questions worth asking depend on which package or visa service the traveller is enquiring about.

### What goes wrong with the naive approach

- One hand-built page per package means every seasonal edit touches code and needs a deploy.
- Copy-pasted pages drift: a fix applied to one package page is missed on its siblings.
- A single generic contact form asks the wrong questions for most enquiries, so staff chase missing details by hand.
- Requirements buried in page copy cannot be reused, checked or updated in one place.

### The design response in one line

Keep the schema stable and move the variation into validated data: sections compose pages, requirement data describes each country, and form definitions describe what each enquiry must collect.

---

## 👥 Users and personas

| Persona | Goal | What the system must guarantee |
|---|---|---|
| Traveller / pilgrim | Compare Hajj, Umrah, tour and visa options and send an enquiry | Clear package and requirement information, a form that asks relevant questions, and confirmation that the enquiry arrived |
| Agency staff | Follow up enquiries with the right context | Every submission reaches them promptly, with the package or service it belongs to |
| Admin | Keep packages, sections and requirements current as seasons and rules change | Safe data editing without a code change or deploy |
| Content reader | Read travel guidance and join the discussion | A blog with comments and replies that stays readable on any device |

---

## 🛠️ What was built

### Catalogue

- Hajj / Umrah / tour packages with section-based page composition
- Multi-country visa services with per-country requirements
- Pages assembled from reusable sections, so two packages can share a structure while carrying different content
- A responsive, reusable component system underneath, so a new section type benefits every page that uses it

### Forms & leads

- Section-based form submission, so the form can match the package or service being enquired about
- Admin + user email notification on every submission: staff see the lead, the traveller sees confirmation
- IP blocking for form abuse, so a repeat abuser can be cut off without closing the form to everyone else
- Validation at the boundary with Zod, so malformed submissions are rejected before they become records or emails

### Content

- Blog with comments and replies
- Responsive, reusable component system
- Content that supports the catalogue instead of sitting apart from it: guidance articles and package pages share components and conventions

---

## 🧭 Use cases

### UC-1 — Traveller enquires about a package

- **Actor:** Traveller / pilgrim
- **Flow:**
  1. Opens a Hajj, Umrah or tour package page composed from sections.
  2. Reads the package details in the order the sections present them.
  3. Completes the section-based enquiry form for that package.
  4. Submits; the submission is validated and checked against blocked IPs.
  5. Receives an email confirmation; staff receive the enquiry by email at the same time.
- **Edge cases:**
  - Invalid or incomplete fields are rejected with a chance to correct them, not silently dropped.
  - A submission from a blocked IP is refused without affecting other travellers.
  - If email delivery fails, the stored submission remains the record staff can fall back to.

### UC-2 — Traveller checks visa requirements for a country

- **Actor:** Traveller
- **Flow:**
  1. Opens the visa service for the destination country.
  2. Reads the per-country requirements held as data for that service.
  3. Sends an enquiry from that service's form if they want agency help.
- **Edge cases:**
  - A country whose requirements change needs a data update, not a new page.
  - A newly added country reuses the same service structure with its own requirement data.

### UC-3 — Admin updates a package for a new season

- **Actor:** Admin
- **Flow:**
  1. Opens the package in the admin.
  2. Edits its sections and details as data.
  3. Publishes; the public page reflects the change without a code deploy.
- **Edge cases:**
  - Malformed section data must be caught by validation before it reaches the public page.
  - Editing one package must not alter sibling packages that share section types.

### UC-4 — Staff handle an abusive form sender

- **Actor:** Agency staff / admin
- **Flow:**
  1. Notices repeated abusive submissions.
  2. Blocks the offending IP.
  3. Genuine enquiries continue to arrive and notify as normal.
- **Edge cases:**
  - A shared or reassigned IP can produce a false positive, so an unblock path must exist.
  - Blocking must never delete or hide genuine submissions already received.

### UC-5 — Reader comments on a blog post

- **Actor:** Content reader
- **Flow:**
  1. Reads a blog post.
  2. Leaves a comment; other readers reply.
- **Edge cases:**
  - Comment content is untrusted input and must be rendered safely.
  - Abusive comments need a moderation path that does not require a deploy.

---

## 🏗️ Architecture

![Obokash architecture](./assets/architecture.svg)

**Core flow:** Package/visa page (sections as data) → enquiry form → validation + IP checks → dual mail → staff follow-up

**Key entities:** Package · VisaService · Section · FormSubmission · BlogPost · Comment · BlockedIp

### Architecture layers

| Layer | Responsibility | Notes |
|---|---|---|
| Presentation | Next.js pages and the reusable component system | Renders sections in the order the data defines |
| Composition | Section-based page assembly | Page structure is data, not a template per package |
| Validation | Zod schemas at the boundary | The same rules guard form input and admin-edited data |
| Application logic | Enquiry handling, notification, IP checks | Dual email notification on every accepted submission |
| Persistence | Prisma over MySQL | Packages, visa services, sections, submissions, blog content, blocked IPs |
| Notification | Email to admin and user | Confirmation for the traveller, lead alert for staff |

### Why these boundaries

- Validation sits at the boundary because data is edited by people: the admin form and the public form are both untrusted until checked.
- Composition is separate from presentation so a new package is new data through existing components, not new components.
- Notification is a side effect of a stored submission, never the only copy of it.

---

## 🔄 Data flow, step by step

### Enquiry flow

1. A traveller opens a package or visa page; the page is composed from its stored sections.
2. The traveller submits the section-based form for that package or service.
3. The submission is validated against its Zod schema; invalid input is returned for correction.
4. The sender IP is checked against the blocked list.
5. An accepted submission is stored as a `FormSubmission` tied to its package or service.
6. Two emails are sent: one to the admin/staff, one confirming receipt to the user.
7. Staff follow up outside the form, with the submission record as the source of truth.

### Content update flow

1. An admin edits package, visa or section data.
2. The edited data is validated before it is saved.
3. The next public page view composes from the updated data — no deploy involved.

### Blog flow

1. A post is published as a `BlogPost`.
2. Readers add `Comment` records; replies nest under their parent comment.
3. Comments render through the same component system as the rest of the site.

---

## 🗃️ Key entities and data model

| Entity | Represents | Key relationships |
|---|---|---|
| `Package` | A Hajj, Umrah or tour offering | Composed of sections; receives form submissions |
| `VisaService` | A visa service for one country | Carries per-country requirements; receives form submissions |
| `Section` | One composable block of a page or form | Belongs to a package or visa service; ordered within it |
| `FormSubmission` | One traveller enquiry | Belongs to the package/service enquired about; triggers dual email |
| `BlogPost` | One article | Has many comments |
| `Comment` | A reader comment or reply | Belongs to a post; a reply belongs to a parent comment |
| `BlockedIp` | An IP barred from submitting forms | Checked on every submission |

### Modelling notes

- Sections are the unit of variation: ordering and content change per package while the section types stay stable.
- Requirements live with the `VisaService` as data, so a rule change for one country touches one record.
- A submission keeps its link to the exact package or service, so staff never have to guess what an enquiry refers to.
- Exact field-level schema details are not published in this sanitised case study.

---

## ⚔️ Engineering conflicts — and how they were resolved

### Conflict 1 — Country variation vs one schema

- **Options considered:**
  1. A page template per country/package type — fastest first version, every season becomes a rewrite.
  2. One rigid schema with a field for every variation — stable, but most fields sit empty for most records.
  3. Requirements and sections stored as data, validated by Zod at the boundary.
- **Resolution:** Option 3. Requirements and sections are stored as data; the schema stays stable across seasons.
- **Trade-off accepted:** Admin UX must make data editing safe, because a data mistake is now a public-page mistake.
- Recorded in [ADR 0001 — Rules as data](docs/adr/0001-rules-as-data.md).

### Conflict 2 — Open forms vs spam

- **Options considered:**
  1. Close the forms behind accounts — stops abuse, but also stops genuine first-time enquiries.
  2. Accept everything and filter by hand — no friction, staff drown in noise.
  3. Keep forms open, validate strictly, block abusive IPs, and notify on every accepted submission.
- **Resolution:** Option 3. Validation, IP blocking and dual notification; leads are never silently lost.
- **Trade-off accepted:** Occasional false positives need an unblock path, and blocking is reactive rather than preventive.

### Conflict 3 — Email as the staff inbox vs a staff dashboard

- **Options considered:**
  1. Dashboard-only leads — tidy, but staff must remember to check it.
  2. Email-only leads — immediate, but email is a fragile record.
  3. Store every submission, then notify by email.
- **Resolution:** Option 3, as built: the stored submission is the record, email is the alert for both admin and user.
- **Trade-off accepted:** Two systems to keep consistent, in exchange for no lead depending on one channel.

---

## 🔐 Security

- **Input validation:** Zod schemas validate public form input and admin-edited data at the boundary.
- **Abuse control:** IP blocking for form abuse, with an unblock path for false positives.
- **Untrusted content:** Blog comments and replies are user input and must be rendered safely, never as raw markup.
- **No silent loss:** A submission is stored before notification, so a mail failure cannot erase a lead.
- **Data minimisation in this write-up:** No real traveller, staff or submission data appears in this case study or its screenshots.
- **Secrets:** Credentials and environment configuration stay out of the repository and out of this document. `[Md to confirm: secret-management detail safe to publish]`

---

## 🧪 Testing

> Test counts and coverage are not published until verified: `[Md to confirm]`.

- **Schema tests:** Section, requirement and form data that should be rejected actually is, for each Zod schema.
- **Enquiry flow tests:** A valid submission is stored and produces both admin and user notifications.
- **Abuse tests:** A blocked IP cannot submit; an unblocked IP can; genuine submissions are unaffected.
- **Composition tests:** A package page renders its sections in stored order, including after an admin edit.
- **Regression habit:** A seasonal data change is checked against a rendered page before it is announced to travellers.

---

## 🚀 Deployment and operations

- **Status:** Live at https://work.obokash.com/
- **Operating model:** Solo full-stack — architecture, build, deploy and operate sit with one person, so operational simplicity is a feature.
- **Content operations:** Seasonal and per-country changes are data edits by the admin, not releases.
- **Release operations:** Code changes ship through the normal Next.js build; database changes go through Prisma.
- **Hosting and pipeline detail:** `[Md to confirm: provider and deploy pipeline safe to publish]`
- **Backups and restore:** `[Md to confirm: backup cadence and last restore check]`

---

## 📡 Observability and failure handling

| Failure | Expected behaviour | Fallback |
|---|---|---|
| Invalid form submission | Rejected with correctable feedback | Traveller resubmits; nothing partial is stored |
| Blocked IP submits | Refused | Admin unblocks if it is a false positive |
| Email delivery fails | Submission remains stored | Staff work from stored submissions |
| Bad section data saved | Validation rejects it before publish | Previous good data stays live |
| Blog comment abuse | Moderation path removes it | IP blocking available for repeat abuse |

- **What to watch:** submission volume, notification failures and blocked-IP hits. `[Md to confirm: current monitoring/alerting setup]`
- **Guiding rule:** failures should degrade to "staff check the stored record", never to "the lead vanished".

---

## 📊 Metrics

> Numbers are published only when verified. Placeholders stay until Md confirms them — no invented metrics.

| Metric | Value |
|---|---|
| Enquiries / month | `[Md to confirm]` |
| Countries served | `[Md to confirm]` |
| Spam blocked / month | `[Md to confirm]` |
| Enquiry-to-follow-up time | `[Md to confirm]` |
| Notification delivery success | `[Md to confirm]` |

---

## 📸 Screenshots

Capture checklist — sanitised screens only: demo/test data, no real names, contact details, payments or credentials. See [screenshots/README.md](screenshots/README.md).

| Screen | File | Status |
|---|---|---|
| Package page | `screenshots/01.png` | To capture — sanitised, no real user data |
| Visa service page | `screenshots/02.png` | To capture — sanitised, no real user data |
| Admin sections | `screenshots/03.png` | To capture — sanitised, no real user data |
| Enquiry inbox | `screenshots/04.png` | To capture — sanitised, no real user data |

- [ ] Package page shows section composition without real traveller data
- [ ] Visa service page shows per-country requirements
- [ ] Admin sections view shows data editing, with test data only
- [ ] Enquiry view shows a test submission, never a real lead

---

## 🗺️ Roadmap

## What I'd do next

- [Md to confirm roadmap items]
- Candidate themes to confirm with Md before publishing as commitments: richer admin safeguards for data editing, stronger form-abuse prevention, and enquiry follow-up tracking beyond email.

---

## 📐 Architecture decisions

- [ADR 0001 — Rules as data](docs/adr/0001-rules-as-data.md) — seasonal rule changes should not need deploys; package/visa variation is modelled in data with Zod schemas at the boundary.

---

<sub>Production code is private. Sanitised engineering case study — architecture and decisions only, no client code or data. · [← Orrery Timepieces](../08-orrery/README.md) · [All case studies](../README.md) · [School Management →](../10-school-management/README.md)</sub>
