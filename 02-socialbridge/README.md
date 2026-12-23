![SocialBridge case study](./assets/hero.svg)

<sub>[← The Bangladesh Standard](../01-newspaper/README.md) · [All case studies](../README.md) · Case study 02 of 12 · [Miko →](../03-miko/README.md)</sub>

<p align="center"><img src="./assets/icon.svg" alt="Project icon" width="110"/></p>

# 🌉 SocialBridge

> Social media scheduler, unified inbox and CRM — nine networks, one calm workspace

**🌐 Live:** [social.thebangladeshstandard.com](https://social.thebangladeshstandard.com)

![Animated live publish flow](./assets/live-flow.svg)

## 🎯 At a glance

| | |
|---|---|
| **Status** | **Live** · Free plan open, paid plans announced soon |
| **Role** | Solo full-stack — architecture, build, deploy, operate |
| **Stack** | TypeScript · Monorepo · OpenAI/Gemini/Anthropic · Shared DB layer |
| **Users** | Creators, small businesses, agencies — 7 roles, owner to viewer |
| **Providers** | OpenAI, Gemini and Anthropic behind one internal interface |
| **Structure** | Monorepo with shared packages for DB, UI and types |
| **Core idea** | Generation, review and scheduling behave identically regardless of which model answered |

SocialBridge is built around one refusal: no single AI provider gets to be a single point of failure for pricing, rate limits or outages. Everything
provider-specific is pushed to one boundary, and the operator-facing workflow — brief, draft, review, schedule, publish, measure — never has to know
which model produced a draft.

Numbers marked are deliberately unpublished until verified; there are no invented metrics in this document. Live features below are verified against the production site on 2026-12-23.


## 🌐 Live product — verified 2026-12-23

**Nine networks, one workspace.** Facebook, Instagram and WhatsApp fully supported; Threads, LinkedIn, X, TikTok, YouTube and Pinterest in beta; Snapchat coming soon.

- 🗓️ **Content calendar** — published, scheduled and draft posts for every account, week by week
- ✍️ **Multi-platform composer** — one post for nine networks, tailored caption/media/format (post, reel, story) per platform; each account publishes separately so one failure never blocks others
- 📥 **Unified inbox** — WhatsApp, Messenger, Instagram Direct and X in one shared list; assignments and internal notes
- 💬 **Comment management** — answer, hide or like across Facebook, Instagram, YouTube, LinkedIn, Threads and X
- 👥 **Contacts & CRM** — profile per customer with tags, notes and full conversation history
- 🔐 **Seven roles** — Owner, Admin, Manager, Publisher, Support agent, Analyst, Viewer; server-checked permissions, optional required 2FA per role
- ⚙️ **Automation rules** — assign, tag, reply or notify on new messages/comments
- 📊 **Analytics** — post performance and team response speed
- 🖼️ **Media library** — images, videos, PDFs with alt text, reused in posts and replies
- 🔌 **API & webhooks** — documented REST API, scoped API keys, hosted connect links, signed webhooks
- 🛡️ **Security** — AES-256-GCM encrypted tokens never sent to browser, 2FA/passkey, audit log, workspace isolation verified per request
- 💳 **Plans** — Free (3 accounts, 2 members, 30 scheduled posts/month, 1 automation, 500 MB); Creator/Business/Agency limits defined, pricing announced soon; server-enforced per-workspace limits

---

## ⚠️ The problem

AI features tied to a single provider inherit that provider's pricing, rate limits and outages; social workflows need generation, review and
scheduling to behave identically regardless of which model answered.

The failure modes of single-provider dependence are mundane, which is what makes them dangerous:

| Dependence | How it bites | What the operator experiences |
|---|---|---|
| Pricing | A price change or a cheaper equivalent model elsewhere | Margins move for reasons unrelated to the product |
| Rate limits | A busy hour hits the provider's ceiling | Drafts queue or fail exactly when content is most needed |
| Outages | Provider downtime becomes product downtime | Scheduling and publishing stall behind a third party |
| Model behaviour | Output format, errors and limits differ per provider | Review UI and error handling fork per provider |
| Retrofitting later | Multi-provider support added after launch | A rewrite of every call site, not a configuration change |

The last row is the architectural one. Provider abstraction is cheap on day one and expensive ever after, because every direct SDK call, every
provider-shaped error message and every token-count assumption becomes a place the second provider does not fit. SocialBridge therefore pays the
abstraction cost up front (ADR 0001) and treats provider choice as routing configuration.

A second, quieter problem sits underneath: social content work is a pipeline, not a prompt box. A brief becomes a draft, a draft needs human review,
an approved draft needs a schedule slot, and a published post needs measuring. If generation is bolted onto the side of that pipeline instead of
modelled inside it, drafts lose their provenance — which brief, which provider, who approved, when it went out — and the workflow cannot be operated
or audited.

---

## 👥 Users & personas

| Persona | Goal | What the system owes them |
|---|---|---|
| **Content operator** | Turn briefs into reviewed, scheduled posts without babysitting models | One drafting/review flow that looks the same for every provider; clear draft state at all times |
| **Admin** | Control providers, workspaces and operator access | Provider configuration, routing/fallback settings, and visibility into cost and failures |
| **Reviewer** | Approve or send back drafts before they are scheduled | The draft, its brief and its generation provenance in one place |
| **Workspace owner** | Keep one brand/team's content and accounts separate from another's | Workspace-scoped accounts, drafts and schedules |

The operator is the constraining persona: if switching provider changes anything the operator can see — other than quality and cost — the abstraction
has leaked.

---

## 🛠️ What was built

### AI layer
- Provider abstraction over OpenAI / Gemini / Anthropic: one typed internal interface for all model calls (ADR 0001)
- Per-provider routing, fallback and cost visibility
- Provider differences — token accounting, error shapes, rate-limit signals — normalised at the boundary so callers handle one vocabulary
- An escape hatch for provider-specific advanced options, so the abstraction does not cap what power users can ask a model to do
- Generation modelled as jobs (`GenerationJob`), so a slow or failed model call is a tracked state, not a hung request

### Platform
- Monorepo: shared packages for DB, UI and types
- Shared DB layer used by every app in the repo, so schema and queries have one home
- Shared types across packages, so a contract change breaks the build instead of breaking at runtime
- Admin tooling for operators
- Package boundaries enforced by package exports, keeping shared code shared deliberately rather than by reaching into internals

### Social workflows
- Content drafting and review flows
- Scheduling/publishing pipeline
- Draft lifecycle as explicit state: brief → draft → human review → schedule → publish → measure
- Human review is a stage in the pipeline, not an optional step — generated content is not published unreviewed
- Workspace and account scoping for content, so drafts and schedules belong to an owner, not to the platform at large

### Operator visibility
- Provider settings as configuration, not code: swapping or reordering providers is an admin action
- Cost visibility per provider
- Fallback behaviour that is observable — when a fallback happens, it should be visible in job state, not silent

---

## 🧭 Use cases

### UC1 — Operator turns a brief into a reviewed draft
- **Actor:** Content operator.
- **Flow:** Operator writes a brief in a workspace → system routes a generation job to the configured provider → draft returns into the review flow
 with its provenance → operator edits, approves or regenerates.
- **Edge cases:** Provider errors or times out (job state shows failure; retry or fallback instead of a lost brief); draft quality poor (regenerate,
 possibly on another provider, without leaving the flow); brief edited after generation (draft must not silently claim to match the new brief).

### UC2 — Primary provider is down or rate-limited
- **Actor:** System (routing layer); operator observes.
- **Flow:** Generation job fails with a provider error → error is normalised → fallback routing sends the job to the next configured provider → draft
 arrives through the same review flow.
- **Edge cases:** All providers failing (draft stays queued/failed with a clear state, brief preserved); fallback provider returns a
 differently-shaped response (normalisation at the boundary absorbs it); fallback silently raising cost (cost visibility must make the switch
 auditable).

### UC3 — Schedule an approved draft
- **Actor:** Content operator / reviewer.
- **Flow:** Approved draft is given a schedule slot → scheduling pipeline holds it until due → publish step runs → outcome recorded against the draft
 for measurement.
- **Edge cases:** Draft edited after scheduling (schedule must reference the approved version or re-enter review); publish step
 fails at due time (state shows failed, not published); two operators scheduling the same draft (one schedule wins, visibly).

### UC4 — Admin changes provider configuration
- **Actor:** Admin.
- **Flow:** Admin updates provider settings/routing → new generation jobs use the new configuration → in-flight jobs finish under the configuration
 they started with.
- **Edge cases:** Invalid credentials for a provider (fail at configuration/test time, not at first operator draft); removing a provider that queued
 jobs target (jobs reroute or fail explicitly); cost limits reached.

### UC5 — Measure what was published
- **Actor:** Content operator / admin.
- **Flow:** Published content is measured → results are read back against draft, provider and schedule provenance → routing and briefs improve from
 evidence.
- **Edge cases:** Channel metrics unavailable or delayed; comparing providers fairly when drafts differ
 in brief and reviewer, not only in model.

---

## 🏗️ Architecture

![SocialBridge architecture](./assets/architecture.svg)

**Core flow:** Brief → provider routing → draft → human review → schedule → publish → measure

| Layer | Responsibility | Key choices |
|---|---|---|
| **Operator surface** | Briefs, draft review, scheduling, admin tooling | Shared UI package from the monorepo |
| **Workflow core** | Draft lifecycle, review state, schedule state | Explicit states; human review is a pipeline stage |
| **Provider abstraction** | One typed interface over OpenAI / Gemini / Anthropic; routing and fallback | Normalises tokens, errors and limits at the boundary (ADR 0001) |
| **Generation jobs** | Tracked, retryable model calls with provenance | `GenerationJob` records provider, state and outcome |
| **Shared packages** | DB layer, UI, types shared across apps | Monorepo; boundaries enforced by package exports |
| **Data** | Workspaces, accounts, drafts, jobs, provider config, schedules | Shared DB layer |

**Design principles that fall out of the problem:**

- **Providers are configuration, not architecture.** Adding or swapping a provider touches the abstraction boundary, not the workflow.
- **One vocabulary inside, many outside.** Errors, limits and token counts are translated once, at the edge.
- **Drafts carry provenance.** Brief, provider, reviewer and schedule stay attached to the content they produced.
- **Review is structural.** The pipeline has no path from generation to publish that skips a human.
- **Shared code is versioned together.** DB, UI and types move as one monorepo, so contracts cannot drift between apps.

---

## 🔄 Data flow, step by step

1. **Brief** — an operator creates a brief inside a workspace, scoped to an account.
2. **Job creation** — the brief becomes a `GenerationJob`; the workflow core records it before any provider is called.
3. **Provider routing** — the routing layer selects a provider from `ProviderConfig` (primary, or fallback order).
4. **Generation** — the provider adapter calls OpenAI, Gemini or Anthropic through the one typed interface and normalises the response, token usage
 and any error.
5. **Fallback (on failure)** — a normalised provider failure triggers routing to the next provider; the job records each attempt rather than hiding
 it.
6. **Draft** — the result lands as a `ContentDraft` linked to its brief, job and provider, in a reviewable state.
7. **Human review** — an operator/reviewer edits, approves or sends the draft back; regeneration creates a new job, not an overwrite of history.
8. **Schedule** — an approved draft receives a `Schedule`; the pipeline holds it until due.
9. **Publish** — at due time the publishing pipeline sends the content out and records the outcome.
10. **Measure** — results are read back against the draft's provenance so provider and brief quality can be compared.

At every step the draft has exactly one visible state. There is no step where content exists only inside a provider response or an operator's browser
tab.

---

## 🗂️ Key entities & data model

**Key entities:** Workspace · Account · ContentDraft · GenerationJob · ProviderConfig · Schedule

| Entity | Purpose | Notes |
|---|---|---|
| `Workspace` | Tenancy/ownership boundary for content | Drafts, accounts and schedules are scoped to a workspace |
| `Account` | A social account content is produced for | Channel specifics are |
| `ContentDraft` | One piece of content and its lifecycle state | Linked to brief, generation job, reviewer and schedule |
| `GenerationJob` | One tracked model call (plus fallback attempts) | Records provider, status, error and cost signals |
| `ProviderConfig` | Routing, fallback and credential configuration per provider | Changing providers is data, not a deploy |
| `Schedule` | When an approved draft should publish | Publish outcome is recorded back against the draft |

The load-bearing modelling decision is that generation is an entity (`GenerationJob`), not a function call. That is what makes fallback, cost
visibility and provenance possible after the fact.

---

## ⚔️ Engineering conflicts — and how they were resolved

### 1. Many providers vs one UX
- **Options considered:** (a) pick one provider and accept lock-in; (b) expose provider choice everywhere in the UI; (c) one internal interface,
 provider differences normalised at the boundary.
- **Resolution:** One internal interface; provider differences (tokens, errors, limits) normalised at the boundary, with an escape hatch kept for
 advanced provider-specific options.
- **Trade-off accepted:** Abstraction hides provider-specific strengths; the escape hatch is the pressure valve, and it must stay the exception or the
 abstraction erodes.

### 2. Monorepo speed vs coupling
- **Options considered:** (a) separate repos per app with published shared packages; (b) one repo, copy-paste shared code; (c) monorepo with shared
 DB/UI/types packages and enforced boundaries.
- **Resolution:** Shared packages versioned together; boundaries enforced by package exports.
- **Trade-off accepted:** Refactors touch multiple apps; type safety catches breakage early, at build time rather than in production.

### 3. Fallback continuity vs cost surprise
- **Options considered:** (a) never fall back — fail visibly and stop; (b) fall back silently; (c) fall back automatically but record every attempt
 and its cost.
- **Resolution:** Automatic fallback with job-level recording and cost visibility, so continuity does not become an unauditable bill.
- **Trade-off accepted:** More state to store and surface; operators must be able to read job history, or the recording is wasted.

### 4. Automation speed vs review quality
- **Options considered:** (a) generate-and-publish; (b) generate, human review, then schedule; (c) human writes, AI only suggests.
- **Resolution:** Human review is a structural pipeline stage between draft and schedule.
- **Trade-off accepted:** Throughput is capped by reviewer attention; the system optimises drafting and scheduling around that cap instead of
 pretending it away.

## 📐 Architecture decisions

- [ADR 0001 — Provider abstraction from day one](docs/adr/0001-provider-abstraction-from-day-one.md)

---

## 🔐 Security

- **Provider credentials:** keys for OpenAI/Gemini/Anthropic are server-side configuration, never shipped to operator browsers.
- **Workspace isolation:** drafts, accounts and schedules are workspace-scoped; one workspace's content and provider configuration must not be
 reachable from another.
- **Admin surface:** provider configuration and routing are admin tooling, separated from day-to-day operator flows.
- **Publish authority:** only reviewed drafts can enter the schedule; the pipeline offers no generate-to-publish shortcut.
- **Provenance as audit:** generation jobs record which provider produced what, so disputed content can be traced to brief, model and reviewer.
- **Secrets in screenshots/docs:** provider settings screens are captured sanitised only — no real keys, account names or customer content.

## 🧪 Testing

Test stack and coverage figures are not published here. The areas this design most needs covered, in priority order:

- **Provider normalisation:** each provider's success, error, rate-limit and token-usage shapes map to the one internal vocabulary.
- **Fallback routing:** primary failure routes to the next provider; total failure leaves the brief preserved in a clear failed state.
- **Draft lifecycle:** no transition reaches schedule/publish without review approval; edits after scheduling follow the confirmed rule.
- **Workspace isolation:** cross-workspace reads/writes of drafts, accounts and provider config are rejected.
- **Monorepo contracts:** shared type/DB package changes break dependent apps at build time, verified in CI.
- **Schedule execution:** due schedules publish once; a failed publish is recorded as failed, never as published.

## 🚀 Deployment & operations

- **Structure:** TypeScript monorepo; shared DB, UI and types packages versioned together.
- **Hosting/runtime:**.
- **Release flow:**; provider swaps are configuration changes and should not need a release.
- **Provider operations:** adding a provider means a new adapter behind the existing interface plus `ProviderConfig`, not workflow changes.
- **Backups / restore:**.
- **Environments:**.

## 📡 Observability & failure handling

| Failure | Detection | Response |
|---|---|---|
| Provider outage / rate limit | Generation job failures with normalised error type | Automatic fallback to next provider; attempts recorded on the job |
| All providers failing | Jobs exhausting fallback order | Briefs preserved in failed/queued state; operators see state, not silence |
| Cost spike | Per-provider cost visibility | Admin reorders routing or caps usage |
| Draft stuck in review | Draft age by state | Operator attention; nothing auto-publishes to clear the queue |
| Publish step fails at due time | Schedule outcome recorded as failed | Retry or manual publish; never reported as published |
| Shared-package breakage | Build/type errors across monorepo apps | Caught before deploy; packages versioned together |

Logging, alerting and uptime tooling specifics are kept private.

---

## 📊 Metrics

> Numbers are published only when verified — no invented metrics.


---

## 📸 Screenshots

| Screen | File | Status |
|---|---|---|
| Dashboard | `screenshots/01.png` | To capture — sanitised, no real user data |
| Draft review | `screenshots/02.png` | To capture — sanitised, no real user data |
| Provider settings | `screenshots/03.png` | To capture — sanitised, no real user data |
| Schedule calendar | `screenshots/04.png` | To capture — sanitised, no real user data |

Capture checklist (see [screenshots/README.md](screenshots/README.md)):

- [ ] Sanitised screens only: demo/test data, no real names, phone numbers, payments or credentials
- [ ] 1600px wide PNG, browser chrome cropped out, consistent framing
- [ ] Provider settings shot shows routing/fallback with keys and account names hidden
- [ ] Draft review shot shows provenance (brief/provider/state) with demo content only

---

## What I'd do next

Roadmap items are; candidates implied by the conflicts above, to be confirmed or replaced by Md:

- Further hardening based on production feedback and measured bottlenecks
- Confirm and document the channel list and publishing mechanism
- Publish verified provider economics (cost per draft, fallback rate) once measured over a stable period
-

---

<sub>Production code is private. Sanitised engineering case study — architecture and decisions only, no client code or data. · [← The Bangladesh Standard](../01-newspaper/README.md) · [All case studies](../README.md) · [Miko →](../03-miko/README.md)</sub>
