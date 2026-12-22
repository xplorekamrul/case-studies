![The Bangladesh Standard case study](./assets/hero.svg)

<sub>[All case studies](../README.md) · Case study 01 of 12 · [SocialBridge →](../02-socialbridge/README.md)</sub>

<p align="center"><img src="./assets/icon.svg" alt="Project icon" width="110"/></p>

# 📰 The Bangladesh Standard

> Bilingual AI newsroom — publishing, verification and distribution operated as one system

## 🎯 At a glance

| | |
|---|---|
| **Status** | Live · operated daily |
| **Live** | https://thebangladeshstandard.com/ |
| **Role** | Solo full-stack — architecture, build, deploy, operate |
| **Stack** | Next.js 16 · React 19 · TypeScript · PostgreSQL/Drizzle · Redis · SeaweedFS (S3) · Auth.js/WebAuthn · OpenAI/Anthropic/Gemini · Coolify |
| **Users** | Editors, readers (BN/EN), Facebook audience |
| **Languages** | Bangla (BN) and English (EN), modelled as one story with per-language fields |
| **Cadence** | Hourly publishing, with district-wise coverage rotation across 64 districts |
| **Taxonomy** | Category tree of 117 categories, plus tags and authors |
| **Core idea** | Automation drafts; verification, image-relevance and SEO gates decide what may publish |

This is not a blog with an AI button added. It is an operating system for a small newsroom: intake, drafting, checking, publishing, featuring and
social distribution are stages of one pipeline, and each stage has a defined owner — machine or human — and a defined failure behaviour.

---

## ⚠️ The problem

A newsroom publishing in Bangla and English at hourly cadence cannot rely on manual CMS work: drafting, image relevance, SEO, homepage featuring and
Facebook distribution each become a bottleneck, and every shortcut costs accuracy.

The bottlenecks compound because they are sequential. A story that is drafted quickly but waits on an image, then waits on SEO fields, then waits on
someone to build a Facebook card, is not a fast story — it is a queue of small manual tasks, each with its own chance of being skipped under time
pressure.

| Pressure | What breaks first | Cost of the shortcut |
|---|---|---|
| Hourly cadence, two languages | The second language version lags or drifts from the first | BN and EN readers effectively read different stories |
| Breaking stories | Verification and image checks get treated as optional | Unverified claims or a wrong, irrelevant image reach readers |
| 117 categories + 64 districts | Coverage becomes whatever the editor remembered today | Whole categories and districts silently go stale |
| Homepage + Facebook distribution | Featuring and photo cards depend on manual follow-up | Published stories that nobody sees |
| Solo operation | Every manual step is one person's time | Cadence collapses the moment that person is busy or away |

Three properties therefore had to hold at the same time, and they pull against each other:

1. **Speed** — drafting and distribution must be largely automated, or the hourly cadence is fiction.
2. **Trust** — nothing unverified, and no irrelevant image, may reach a reader just because the clock said so.
3. **Parity** — Bangla and English are one story, not two copies that can disagree.

The design answer is to separate *drafting* from *permission to publish*. Automation is allowed to be fast and prolific at the draft stage; publishing
is gated. That single separation shapes the architecture, the data model and most of the conflicts below.

---

## 👥 Users & personas

| Persona | Goal | What the system owes them |
|---|---|---|
| **Editor / operator** | Keep the hourly cadence without doing every step by hand | Drafts prepared for review, gates that explain what is missing, autosave so work is never lost |
| **Bangla reader** | Read the story in Bangla, complete and current | A BN version that is a first-class field set, not a machine afterthought |
| **English reader** | Read the same story in English | EN fields bound to the same article record, so facts cannot drift between languages |
| **Facebook audience** | Discover the story in the feed and click through | A photo card with a clear headline image and a first-comment link to the article |
| **District reader** | See their district covered, not only the capital | A 64-district rotation so coverage is systematic rather than memory-driven |
| **Admin** | Control who can publish and feature | Role-based admin access with WebAuthn/passkey-capable sign-in |

The editor is the constraining persona: every feature is judged by whether it removes a manual step from the hourly cycle or merely moves it. Readers
never see the pipeline — they see its failures, which is why the gates exist.

---

## 🛠️ What was built

### Editorial core
- BN+EN article model with per-language headline, body, alt text and SEO fields
- Category tree (117 categories), tags, authors, homepage placements
- Draft autosave, review queue, scheduled/publish-time control
- One article record per story, so a correction is made once and both language views stay consistent
- Author attribution as structured data, so bylines are consistent across articles and languages

### AI newsroom
- Multi-provider generation (OpenAI / Anthropic / Gemini) behind one worker queue
- Image generation + relevance gate before publish
- SEO scoring checklist enforced in the editor
- Generation runs as queued jobs with status, never as a blocking call inside the editor (see ADR 0001)
- Provider failure degrades to a manual or external image path; it never blocks the story itself

### Verification and quality gates
- Verification step sits in the pipeline before drafting is treated as publishable, not as an after-the-fact correction process
- Image-relevance gate: the image must visibly match the story before publish
- SEO gate: per-language SEO fields and score checked in the editor
- Completeness checks as publish gates, not advisory warnings (see ADR 0002)

### Distribution
- Facebook photo-card generation and posting with first-comment link
- Homepage Featured rotation, so the featured story changes instead of sitting stale
- Polls on current topics
- District-wise coverage rotation (64 districts), so regional coverage is a rotation the system tracks rather than a habit

### Platform
- WebAuthn/passkey-capable auth, role-based admin
- Redis-backed queues, S3 media storage (SeaweedFS)
- Containerised deploy (Coolify)
- PostgreSQL with Drizzle as the data layer; Next.js 16 / React 19 / TypeScript across the app

---

## 🧭 Use cases

### UC1 — Publish the hourly story in both languages
- **Actor:** Editor, assisted by the AI worker queue.
- **Flow:** Source signal arrives → verification → BN+EN draft generated → image generated and checked for relevance → SEO checklist satisfied →
  publish → homepage placement considered → Facebook photo card posted with first-comment link.
- **Edge cases:** One language version incomplete (gate holds publish); image irrelevant to the headline (gate rejects, regenerate or replace);
  provider timeout (job retries; editor keeps working on the next story).

### UC2 — Breaking story interrupts the routine
- **Actor:** Editor.
- **Flow:** Hot story is drafted and verified first, ahead of routine queue work → published → becomes the homepage Featured story → photo card posted
  for both language audiences where the story warrants it.
- **Edge cases:** Facts still developing (publish what is verified, update the same record); featured slot must rotate away from the previous story
  rather than accumulate.

### UC3 — District coverage rotation
- **Actor:** Editor following the rotation; system tracks coverage.
- **Flow:** Next districts in the 64-district rotation are picked → BN+EN district articles drafted, gated and published → rotation state advances
  only once the articles are actually live.
- **Edge cases:** A district has no fresh story that hour (rotation must not mark it covered on the basis of a draft); duplicate coverage of the same
  district while others starve.

### UC4 — Image generation fails or produces the wrong scene
- **Actor:** Editor; AI worker.
- **Flow:** Generation job fails or the relevance gate rejects the result → editor regenerates, switches provider, or supplies an external/manual
  image → alt text set per language → gate re-checked → publish proceeds.
- **Edge cases:** Image carries another organisation's signage or the wrong person/uniform for the story (must not publish); alt text overwritten when
  switching language in the editor (per-language fields must stay separate).

### UC5 — Poll on a current topic
- **Actor:** Editor creates; readers vote.
- **Flow:** Poll attached to a current topic → readers answer → results shown alongside coverage.
- **Edge cases:** Poll left running after the topic is stale; duplicate or abusive voting `[Md to confirm controls]`.

---

## 🏗️ Architecture

![The Bangladesh Standard architecture](./assets/architecture.svg)

**Core flow:** Source signal → verification → BN+EN draft → image gate → SEO gate → publish → Featured + photo card → distribution

| Layer | Responsibility | Key choices |
|---|---|---|
| **Reader surface** | BN/EN article pages, homepage, category and district browsing, polls | Next.js 16 / React 19, TypeScript |
| **Editorial admin** | Drafting, review queue, SEO panel, homepage placements, scheduling | Role-based admin; editor enforces the gates |
| **AI worker** | Text and image generation across providers, with retry and status | Redis-backed queue; OpenAI / Anthropic / Gemini behind one interface |
| **Gates** | Verification, image relevance, SEO and completeness checks before publish | Gates block publish; they are not warnings (ADR 0002) |
| **Distribution** | Facebook photo cards + first-comment links, Featured rotation | Card generated from the published article, not hand-built |
| **Data** | Articles, translations, taxonomy, media, polls, jobs | PostgreSQL via Drizzle; media in SeaweedFS (S3) |
| **Identity** | Admin sign-in and authorisation | Auth.js with WebAuthn/passkey capability |
| **Runtime** | Containerised deployment and operation | Coolify |

**Design principles that fall out of the problem:**

- **Draft fast, publish gated.** Automation optimises the draft stage; correctness is enforced at the publish boundary.
- **One story, two field sets.** Language is data on the article, never a second article.
- **Nothing slow inline.** Generation is queued work with visible status; the editor never waits on a model call (ADR 0001).
- **Distribution is part of publishing.** A story is not "done" when it is live; it is done when it is featured appropriately and its photo card is
  out.
- **Coverage is state, not memory.** Category and district coverage are tracked so gaps are visible instead of discovered by readers.

---

## 🔄 Data flow, step by step

1. **Signal intake** — a story candidate enters the pipeline from editorial monitoring `[Md to confirm intake sources]`.
2. **Verification** — the claim is checked before it is treated as a story; unverified material does not proceed to a publishable draft.
3. **Draft generation** — a generation job is enqueued; a worker calls the selected provider (OpenAI / Anthropic / Gemini) and writes BN and EN
   headline, body and SEO fields onto one article record.
4. **Image generation** — an image job produces a candidate image, stored as a media asset in S3-compatible storage (SeaweedFS).
5. **Image gate** — the image is checked for relevance to the headline/story; a mismatch sends the story back to step 4 or to a manual image, never
   forward to publish.
6. **Editor review** — the editor reviews both languages, sets category, tags, author and alt text, and satisfies the SEO scoring checklist; autosave
   protects in-progress work.
7. **Publish** — scheduled or immediate publish flips the article live in both languages from the same record.
8. **Featuring** — homepage placement is set or rotated; a hot story takes the Featured slot.
9. **Distribution** — a Facebook photo card is generated from the article and posted, with the article link in the first comment.
10. **Feedback** — reader and Facebook response informs the next cycle; corrections edit the same record so every surface converges.

Failure at any step leaves the article in a known state (draft, gated, scheduled, live) rather than half-published — see failure handling below.

---

## 🗂️ Key entities & data model

**Key entities:** Article · ArticleTranslation · Category · Author · Tag · MediaAsset · Poll · PhotoCard · AiJob

| Entity | Purpose | Notes |
|---|---|---|
| `Article` | The single record for one story | Owns status (draft/review/scheduled/live), category, author, placements |
| `ArticleTranslation` | Per-language headline, body, alt text, SEO fields | BN and EN rows bound to one article — no drift between copies |
| `Category` | The 117-category taxonomy tree | Coverage per category is queryable, so empty categories are visible |
| `Author` | Bylines as structured data | Consistent attribution across languages |
| `Tag` | Cross-cutting topics | Complements the category tree |
| `MediaAsset` | Generated or supplied images | Stored in SeaweedFS (S3); carries per-language alt text |
| `Poll` | Reader poll on a current topic | Question plus constrained answer options |
| `PhotoCard` | Generated Facebook card for an article | Derived from the article; posted with a first-comment link |
| `AiJob` | One queued generation task | Provider, status and retry state; queue depth is an operational signal |

The load-bearing modelling decision is `Article` + `ArticleTranslation`: everything language-specific lives in the translation, everything factual and
structural (category, author, status, placements) lives once on the article.

---

## ⚔️ Engineering conflicts — and how they were resolved

### 1. Publishing speed vs factual accuracy
- **Options considered:** (a) publish fast, correct later; (b) advisory checklists editors may skip under pressure; (c) hard gates before publish.
- **Resolution:** Verification and image-relevance gates sit before publish, not after; automation drafts, gates decide. Advisory checks failed
  exactly when they mattered — under deadline pressure (ADR 0002).
- **Trade-off accepted:** Slower per article; fewer corrections and wrong-image incidents.

### 2. Two languages, one story
- **Options considered:** (a) separate BN and EN articles linked by a translation pointer; (b) single article record with per-language fields; (c)
  publish one language and machine-translate on read.
- **Resolution:** Single article record, per-language fields; language switch is a view, not a copy.
- **Trade-off accepted:** Editor complexity; no BN/EN drift. The editor must keep per-language fields (including alt text and SEO) cleanly separated
  on language switch — the known sharp edge of this design.

### 3. AI provider cost/failure vs continuity
- **Options considered:** (a) one provider, inline calls; (b) one provider, queued; (c) multi-provider abstraction behind a queue with retries.
- **Resolution:** Provider abstraction + queue retries; generation failure degrades to manual/external image, never blocks the story.
- **Trade-off accepted:** More moving parts to operate — three provider integrations, a queue, and per-provider failure modes.

### 4. Automation vs editorial judgement
- **Options considered:** (a) fully automatic publish; (b) automation drafts, human approves; (c) human writes, automation only distributes.
- **Resolution:** Automation drafts and distributes; gates plus editor review decide publish and featuring. The human is removed from transcription,
  not from judgement.
- **Trade-off accepted:** The cadence still depends on an editor being present to clear gates `[Md to confirm any fully-automatic paths]`.

### 5. Coverage breadth vs depth
- **Options considered:** (a) cover what is loudest; (b) fixed category and district rotations; (c) audience-data-driven coverage only.
- **Resolution:** Rotations (117 categories, 64 districts) guarantee breadth; hot stories interrupt the rotation rather than wait for it.
- **Trade-off accepted:** Some rotation slots produce routine stories while a developing story elsewhere waits its turn — mitigated by the interrupt
  rule.

## 📐 Architecture decisions

- [ADR 0001 — Queue AI work, never inline](docs/adr/0001-queue-ai-work-never-inline.md)
- [ADR 0002 — Gates before publish](docs/adr/0002-gates-before-publish.md)

---

## 🔐 Security

- **Admin identity:** Auth.js with WebAuthn/passkey-capable sign-in; role-based admin so publish/feature permissions are not all-or-nothing.
- **Publish authority:** gates are enforced server-side at the publish boundary, so a crafted request cannot skip verification, image or SEO checks
  `[Md to confirm enforcement points]`.
- **Provider credentials:** AI provider keys live server-side in the worker, never in the reader-facing client `[Md to confirm secret management]`.
- **Media:** uploads and generated images are stored as media assets in S3-compatible storage; article images must pass the relevance gate, which also
  keeps other organisations' signage out of published stories.
- **Social tokens:** Facebook posting credentials are treated as production secrets; a disconnected or expired token must degrade to "card prepared,
  post manually" rather than block the article `[Md to confirm token handling]`.
- **Data minimisation:** reader-facing surfaces need no reader accounts for reading; poll voting controls are `[Md to confirm]`.

## 🧪 Testing

Test stack and coverage figures are `[Md to confirm]` — not invented here. The areas this design most needs covered, in priority order:

- **Gate behaviour:** an article failing verification, image-relevance or SEO checks cannot transition to live, via UI or API.
- **Language separation:** editing BN fields never mutates EN fields (and vice versa), including alt text and SEO fields, across editor language
  switches.
- **Autosave and draft restore:** restoring a draft never overwrites a published article; autosave cannot resurrect stale content over live content.
- **Queue semantics:** generation jobs retry, report status, and fail into a manual path without blocking the editor.
- **Distribution:** photo-card generation from a published article, and first-comment link language matching the card language.
- **Rotation state:** district/category coverage advances only on verified live articles, not on drafts.

## 🚀 Deployment & operations

- **Runtime:** containerised deployment via Coolify; PostgreSQL, Redis and SeaweedFS (S3) as backing services.
- **Release flow:** `[Md to confirm branch/CI/deploy steps]` — production merges and deploys are operator-controlled.
- **Daily operation:** hourly publishing cycle, district rotation, Featured rotation, photo-card distribution, and periodic polls, run as one routine
  rather than separate chores.
- **Backups / restore:** `[Md to confirm backup schedule and last restore test]`.
- **Environments:** `[Md to confirm staging setup]`.

## 📡 Observability & failure handling

| Failure | Detection | Response |
|---|---|---|
| AI provider outage or invalid key | Generation jobs fail/retry; queue depth grows | Switch provider or fall back to manual/external image; story still publishes |
| Queue backlog | Queue depth is a watched operational signal (ADR 0001) | Editor works on review/distribution while generation catches up |
| Wrong or irrelevant image | Image-relevance gate before publish; reader/editor spot-check after | Replace image on the same article record; repost card if already distributed |
| Facebook disconnected / token expired | Photo-card post fails while article is live | Card is prepared for manual posting; article is never blocked by distribution |
| Rate limiting on admin/site | Publish or admin actions delayed with explicit errors | Work sequentially, retry after the window; log the incident for fixing |
| Draft/autosave anomaly | Published content differs from what was approved | Restore from the article record; treat as a critical bug, not an editorial error |
| Featured slot goes stale | Homepage check in the daily routine | Rotate Featured to the current hot story |

Logging, alerting and uptime tooling specifics are `[Md to confirm]`.

---

## 📊 Metrics

> Numbers are published only when verified. Placeholders stay until Md confirms them — no invented metrics.

| Metric | Value |
|---|---|
| Articles published / month | `[Md to confirm]` |
| Median draft→live time | `[Md to confirm]` |
| AI cost per article | `[Md to confirm]` |
| Correction rate | `[Md to confirm]` |
| BN/EN parity (share of stories live in both languages) | `[Md to confirm]` |
| District rotation completion time (64 districts) | `[Md to confirm]` |
| Photo-card post success rate | `[Md to confirm]` |
| Gate rejection rate (image / SEO / verification) | `[Md to confirm]` |

---

## 📸 Screenshots

| Screen | File | Status |
|---|---|---|
| Homepage (BN) | `screenshots/01.png` | To capture — sanitised, no real user data |
| Article page | `screenshots/02.png` | To capture — sanitised, no real user data |
| Admin editor + SEO panel | `screenshots/03.png` | To capture — sanitised, no real user data |
| Photo card on Facebook | `screenshots/04.png` | To capture — sanitised, no real user data |

Capture checklist (see [screenshots/README.md](screenshots/README.md)):

- [ ] Sanitised screens only: demo/test data, no real names, phone numbers, payments or credentials
- [ ] 1600px wide PNG, browser chrome cropped out, consistent framing
- [ ] Editor shot shows both language fields and the SEO panel/gates

---

## What I'd do next

Roadmap items are `[Md to confirm]`; candidates implied by the conflicts above, to be confirmed or replaced by Md:

- [Md to confirm roadmap items]
- Strengthen editor language-switch safety so per-language fields can never overwrite each other
- Publish verified metrics (cadence, gate rejection, correction rate) once measured over a stable period
- `[Md to confirm: search, newsletter, app, or other reader surfaces]`

---

<sub>Production code is private. Sanitised engineering case study — architecture and decisions only, no client code or data. · [All case studies](../README.md) · [SocialBridge →](../02-socialbridge/README.md)</sub>
