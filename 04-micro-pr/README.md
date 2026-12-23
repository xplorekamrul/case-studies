![micro-pr case study](./assets/hero.svg)

<sub>[← Miko](../03-miko/README.md) · [All case studies](../README.md) · Case study 04 of 12 · [Turf →](../05-turf/README.md)</sub>

<p align="center"><img src="./assets/icon.svg" alt="micro-pr icon" width="110"/></p>

# 🔀 micro-pr — MyMiko PR Operations Platform

> Manage every story. Measure every impact. — media monitoring, campaigns, press releases, publisher bookings, crisis response and analytics in one workspace.

**🌐 Live:** [pr.thebangladeshstandard.com](https://pr.thebangladeshstandard.com/)

![Animated live campaign flow](./assets/live-flow.svg)

## 🎯 At a glance

| | |
|---|---|
| **Status** | **Live** — PR operations platform for Bangladesh |
| **Role** | Solo full-stack — architecture, build, deploy, operate |
| **Stack** | TypeScript |
| **Workspaces** | Agency workspace · Client portal · Publisher portal — strict separation |
| **Modules** | 15 modules, one workflow from brief to final report |

## ⚠️ The problem

PR work in Bangladesh is scattered across spreadsheets, chat threads and phone calls: coverage in one place, journalist contacts in another, client approvals lost in messages, publisher bookings negotiated ad hoc, and crisis response improvised under pressure. No single record answers: what was placed, who approved it, what it cost, and what impact it had.

## 🛠️ What was built — fifteen modules

| # | Module | What it does |
|---:|---|---|
| 01 | 📡 Media Monitoring | Online, print, TV, radio and social coverage tracked against keyword profiles, with sentiment and reach per item |
| 02 | 🗞️ Journalist Profiles | Media database of outlets and journalists — beats, contacts, every interaction in one profile |
| 03 | 🎯 Campaign Management | Briefs, budgets, deliverables, content calendar and client approvals per campaign |
| 04 | 📨 Press Release Distribution | Write → review → approve → send to targeted lists, per-recipient delivery status |
| 05 | 👂 Social Listening | Social conversations by platform with sentiment and engagement |
| 06 | 📊 PR Analytics | Coverage trends, sentiment, share of voice, top outlets, campaign performance — CSV/PDF export |
| 07 | 🚨 Crisis & Reputation | Incidents by severity, response timeline, holding statements ready |
| 08 | 🤖 AI PR Intelligence | Draft press releases, pitches, coverage summaries and holding statements with your own AI provider key (BYO key) |
| 09 | 🌟 Influencer & Creator PR | Creator database and collaboration pipeline, prospect to paid |
| 11 | 🛒 Media Booking Marketplace | Book sponsored articles, interviews and placements directly with publishers |
| 12 | 🤝 Media Relations CRM | Pitch pipeline with stages, follow-ups and outcomes per journalist |
| 13 | 🏛️ Newsroom | Public online newsroom for announcements, press releases and media kits |
| 14 | 🔭 Competitive Intelligence | Competitor coverage compared by share of voice and sentiment |
| 15 | 🔎 AI Search Visibility | Track whether AI assistants mention your brand for prompts that matter |

## 👥 Three workspaces, strict separation

Each organization only ever sees its own data. Roles decide what every person can view, edit, approve or export.

- **Agency workspace** — run every client's campaigns, media lists, monitoring, bookings, crisis response and reports from one dashboard.
- **Client portal** — clients approve content, follow progress, see coverage and download shared reports — nothing else.
- **Publisher portal** — publishers list rate cards, quote on booking requests, submit live links as proof and track earnings.

## 🔄 How a campaign runs

1. **Brief & plan** — objectives, audience, budget lines, deliverables.
2. **Approve** — content goes to the client portal; approvals and change requests are logged.
3. **Distribute & book** — press releases to lists; placements booked in the marketplace.
4. **Monitor & report** — coverage, sentiment and share of voice tracked, then shared as a client report.

## 🏗️ Architecture

![micro-pr architecture](./assets/architecture.svg)

| Layer | Responsibility |
|---|---|
| **Clients** | Agency, client and publisher portals — same system, role-scoped views |
| **Service** | Campaign, monitoring, distribution, booking and analytics modules |
| **AI boundary** | BYO provider key — drafting/summarisation never hard-wired to one vendor |
| **Data** | Organization-scoped records; every approval and placement attributable |

## ⚔️ Engineering conflicts

| Conflict | Resolution | Trade-off accepted |
|---|---|---|
| Agency power vs client confidentiality | Strict workspace separation; client portal sees only its own campaigns, coverage and reports | More permission surface to test on every module |
| Publisher marketplace vs quality control | Rate cards, quotes and live-link proof before earnings are tracked as complete | Booking flow has more states than a simple order |
| AI drafting speed vs reputational risk | AI drafts with the agency's own key; human review/approval gate before distribution, holding statements pre-approved for crisis | Drafts are never auto-sent |
| Monitoring breadth (print/TV/radio/social) vs signal quality | Keyword profiles with sentiment and reach per item, share-of-voice derived from tracked coverage | Coverage quality depends on profile tuning |

## 📐 Architecture decisions

- [ADR 0001 — Review-first workflow](docs/adr/0001-review-first-workflow.md)

## 🔐 Security

- Organization isolation enforced server-side; roles gate view/edit/approve/export.
- AI provider keys are bring-your-own and stay server-side.

## 📊 Metrics

Unverified numbers are deliberately unpublished. Live product: [pr.thebangladeshstandard.com](https://pr.thebangladeshstandard.com/)

## 🗺️ Roadmap

- Further hardening based on production feedback and measured bottlenecks.
