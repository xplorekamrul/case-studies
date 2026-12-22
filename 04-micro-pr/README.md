![micro-pr case study](./assets/hero.svg)

<sub>[← Miko](../03-miko/README.md) · [All case studies](../README.md) · Case study 04 of 12 · [Turf →](../05-turf/README.md)</sub>

<p align="center"><img src="./assets/icon.svg" alt="Project icon" width="110"/></p>

# 🔀 micro-pr

> Pull-request workflow tool — small, focused, review-first

## 🎯 At a glance

| | |
|---|---|
| **Status** | Private · [Md to confirm status] |
| **Live** | [Md to confirm live link] |
| **Role** | Solo full-stack — architecture, build, deploy, operate |
| **Stack** | TypeScript · [Md to confirm stack] |
| **Users** | [Md to confirm target users] |
| **Platform** | [Md to confirm: GitHub / GitLab / Bitbucket / self-hosted / other] |
| **Form factor** | [Md to confirm: web app / CLI / bot / GitHub App / extension / other] |
| **Core idea** | Small, focused, review-first pull requests `[Md to confirm exact mechanism]` |

> **Honesty note:** micro-pr's features are not yet confirmed for publication. This study therefore keeps the full case-study structure — problem, users, features, use cases, architecture, data flow, entities, conflicts, security, testing, deployment, observability, metrics, screenshots, roadmap — but every unconfirmed fact stays as an explicit `[Md to confirm]` placeholder or a question for Md. Nothing below should be read as a shipped feature until Md replaces the placeholder. No features, users, numbers or decisions have been invented to fill the gaps.

---

## ⚠️ The problem

[Md to confirm: the exact review bottleneck micro-pr removes — e.g. oversized PRs, slow first review, missing checks.]

To confirm the problem statement, Md to pick or replace the primary bottleneck:

- [ ] Oversized PRs that reviewers cannot meaningfully review `[Md to confirm]`
- [ ] Slow time-to-first-review; PRs wait unowned `[Md to confirm]`
- [ ] Missing or inconsistent automated checks before review `[Md to confirm]`
- [ ] Reviewers routed by guesswork instead of ownership/expertise `[Md to confirm]`
- [ ] Merge decisions made without a clear gate (checks + approval) `[Md to confirm]`
- [ ] Something else: `[Md to confirm in Md's own words]`

| Question | Answer |
|---|---|
| Who feels this problem today, and how often? | `[Md to confirm]` |
| What does the bottleneck cost (delay, defects, reviewer fatigue)? | `[Md to confirm — no invented numbers]` |
| What do teams do today instead (process, scripts, platform features)? | `[Md to confirm]` |
| Why is the existing workaround not enough? | `[Md to confirm]` |
| What does "small, focused, review-first" mean operationally here? | `[Md to confirm definition, e.g. size limit, single-concern rule]` |
| What is explicitly out of scope for micro-pr? | `[Md to confirm non-goals]` |

---

## 👥 Users & personas

Target users are `[Md to confirm target users]`. The table below is a template: Md to confirm which roles exist, rename them to the real ones, and
delete the rest. Roles are listed because the confirmed core flow (PR opened → checks → review routing → decision → merge gate) implies at least an
author and a reviewer; no further user claims are made.

| Persona (template) | Goal | What the system would owe them |
|---|---|---|
| **PR author** `[Md to confirm]` | Get a small, focused change reviewed and merged without chasing people | Clear feedback on size/checks before review; visible review state |
| **Reviewer** `[Md to confirm]` | Review changes that are actually reviewable, in priority order | Routed requests that match their ownership; context to decide quickly |
| **Team lead / maintainer** `[Md to confirm whether this role exists]` | Keep review quality and merge discipline consistent | Visibility into queue, gates and exceptions |
| **Admin** `[Md to confirm whether this role exists]` | Configure rules per repo/team | Rule configuration without code changes `[Md to confirm]` |

- [ ] Primary persona confirmed: `[Md to confirm]`
- [ ] Team size / repo count it is built for: `[Md to confirm]`

---

## 🛠️ What was built

Features are unconfirmed. Each group below preserves the original placeholders and adds the specific questions whose answers will turn the group into
real feature bullets. Until then, treat every line as a question, not a claim.

### Workflow
- [Md to confirm core PR flow]
- Review state tracking [Md to confirm]
- How does a PR enter micro-pr: webhook, polling, manual import, CLI, or other? `[Md to confirm]`
- What states can a PR be in, and who/what moves it between states? `[Md to confirm state list]`
- Does micro-pr split large PRs, suggest splits, block them, or only report size? `[Md to confirm]`
- Are authors notified of state changes, and where (PR comment, chat, email, dashboard)? `[Md to confirm]`

### Checks
- [Md to confirm automated checks]
- Small/focused change enforcement [Md to confirm]
- Which checks exist (size, file count, tests, lint, ownership, description quality, other)? `[Md to confirm list]`
- Are checks blocking, warning-only, or configurable per repo? `[Md to confirm]`
- Where do check results surface (PR status, comment, dashboard, CLI output)? `[Md to confirm]`
- Can a check be overridden, by whom, and is the override recorded? `[Md to confirm]`

### Review routing
- How are reviewers chosen (ownership files, round-robin, load, expertise, manual)? `[Md to confirm — routing appears in the core flow, mechanism
  unconfirmed]`
- What happens when the routed reviewer is unavailable? `[Md to confirm escalation/reminder behaviour]`
- Is there a review queue/priority view? `[Md to confirm]`

### Decision and merge gate
- What counts as the decision (approve / request changes / comment), and how is it recorded? `[Md to confirm]`
- What must be true for the merge gate to open (checks green, approvals count, no blocking comments)? `[Md to confirm]`
- Does micro-pr merge itself, enable auto-merge, or only report readiness? `[Md to confirm]`
- What happens on a stale approval (new commits after approval)? `[Md to confirm]`

### Platform and integration
- Hosting platform integrated with: `[Md to confirm: GitHub / GitLab / Bitbucket / other]`
- Integration mechanism (GitHub App, OAuth, personal token, webhook, API polling): `[Md to confirm]`
- Repos/teams supported, and how a repo is onboarded: `[Md to confirm]`

---

## 🧭 Use cases

Use-case templates derived only from the confirmed core flow. Md to confirm actor, exact flow and edge-case handling for each; delete any use case
micro-pr does not support.

### UC1 — Author opens a pull request
- **Actor:** `[Md to confirm: PR author]`
- **Flow (template):** PR opened → micro-pr picks it up `[Md to confirm mechanism]` → checks run → review routing assigns reviewer(s) → author sees
  state `[Md to confirm surface]`.
- **Edge cases to confirm:** PR opened as draft; PR from a fork; PR touching files with no owner; author is also the only eligible reviewer.

### UC2 — PR is too large or unfocused
- **Actor:** `[Md to confirm]`
- **Flow (template):** Checks evaluate size/focus `[Md to confirm rule]` → result is reported `[Md to confirm: block / warn / suggest split]` → author
  responds.
- **Edge cases to confirm:** Generated files or lockfiles inflating size; legitimate large refactors; rename-only changes; binary assets.

### UC3 — Reviewer is routed and decides
- **Actor:** `[Md to confirm: reviewer]`
- **Flow (template):** Routing selects reviewer(s) `[Md to confirm rule]` → reviewer reviews → decision recorded `[Md to confirm: approve / request
  changes]` → state updates for author.
- **Edge cases to confirm:** Reviewer unavailable or on leave; multiple reviewers disagreeing; decision on an outdated commit; reviewer requesting
  changes repeatedly.

### UC4 — Merge gate evaluation
- **Actor:** `[Md to confirm: system / maintainer / author]`
- **Flow (template):** Checks green + decision satisfied `[Md to confirm exact gate]` → gate opens → merge happens or is enabled `[Md to confirm who
  merges]`.
- **Edge cases to confirm:** Checks flaking or re-running; base branch moved (conflicts / behind); approval dismissed by new commits; emergency/hotfix
  bypass and its audit trail.

### UC5 — Checks fail
- **Actor:** `[Md to confirm]`
- **Flow (template):** A check fails → failure is surfaced with a reason `[Md to confirm surface]` → author fixes and pushes → checks re-run →
  routing/decision state updates.
- **Edge cases to confirm:** Flaky checks; check infrastructure down (fail open or closed?); partial re-runs; author force-pushes.

---

## 🏗️ Architecture

![micro-pr architecture](./assets/architecture.svg)

**Core flow:** PR opened → checks → review routing → decision → merge gate

The architecture diagram above is the existing asset; the layer table below is a template for Md to confirm against the real system. Layer names
follow the core flow only — no component is claimed to exist until confirmed.

| Layer (template) | Responsibility to confirm | Md to confirm |
|---|---|---|
| **Intake** | How PR events arrive (webhook / polling / manual) | `[Md to confirm]` |
| **Checks engine** | Evaluating size/focus and any automated checks | `[Md to confirm checks and where they run]` |
| **Routing** | Choosing reviewer(s) for a PR | `[Md to confirm routing rule]` |
| **State store** | Review state tracking across the PR lifecycle | `[Md to confirm database / storage]` |
| **Decision & gate** | Recording decisions; evaluating the merge gate | `[Md to confirm gate rules]` |
| **Surfaces** | Where authors/reviewers see state (dashboard, comments, CLI, chat) | `[Md to confirm surfaces]` |
| **Integration** | Platform API client and auth (App / OAuth / token) | `[Md to confirm platform and auth]` |

**Design principles:** `[Md to confirm — e.g. does micro-pr advise or enforce? Is it stateless over the platform API or does it own state? What must
never happen (e.g. merging without approval)?]`

- Principle 1: `[Md to confirm]`
- Principle 2: `[Md to confirm]`
- Principle 3: `[Md to confirm]`

---

## 🔄 Data flow, step by step

Template flow from the confirmed core flow; each step needs Md's confirmation of mechanism and failure behaviour.

1. **PR opened** — the PR appears on the hosting platform `[Md to confirm platform]`; micro-pr learns of it via `[Md to confirm: webhook / polling /
   manual]`.
2. **Checks** — automated checks evaluate the PR `[Md to confirm which checks, blocking or warning]`; results are recorded and surfaced `[Md to
   confirm where]`.
3. **Review routing** — reviewer(s) are selected `[Md to confirm rule]` and notified `[Md to confirm channel]`.
4. **Review** — the reviewer examines the change; discussion happens `[Md to confirm: on platform / in micro-pr]`.
5. **Decision** — approve / request changes is recorded `[Md to confirm how, and whether stale decisions expire]`.
6. **Merge gate** — gate conditions are evaluated `[Md to confirm conditions]`; if unmet, the blocking reason is shown `[Md to confirm where]`.
7. **Merge** — the PR is merged by `[Md to confirm: micro-pr / platform auto-merge / human]`, or returned to the author with the blocking reason.
8. **Aftermath** — state is closed out and any metrics recorded `[Md to confirm what is stored, and for how long]`.

Failure behaviour per step (retry, fail open, fail closed, notify whom) is `[Md to confirm]`.

---

## 🗂️ Key entities & data model

**Key entities:** [Md to confirm entities]

Candidate entities implied by the core flow, for Md to confirm, rename or delete. None is claimed to exist in the current implementation.

| Candidate entity | Would represent | Md to confirm |
|---|---|---|
| `PullRequest` | A PR under micro-pr's workflow, with its current state | `[Md to confirm]` |
| `CheckResult` | Outcome of one automated check on one PR revision | `[Md to confirm]` |
| `ReviewAssignment` | Routing outcome: who was asked to review, when, why | `[Md to confirm]` |
| `ReviewDecision` | Approve / request-changes decision and its commit scope | `[Md to confirm]` |
| `MergeGateEvaluation` | Gate conditions and result at a point in time | `[Md to confirm]` |
| `Repository` / `Team` | Onboarded repo/team and its rule configuration | `[Md to confirm]` |
| `User` | Author/reviewer identity mapped from the platform | `[Md to confirm]` |

- Storage technology: `[Md to confirm database / storage]`
- Source of truth (platform API vs micro-pr's own store): `[Md to confirm]`

---

## ⚔️ Engineering conflicts — and how they were resolved

The two conflicts below are preserved from the original study; their resolutions are unconfirmed. Candidate options are listed as a menu for Md to
identify the real choice and trade-off — no option is claimed as chosen.

### 1. Review speed vs quality
- **Options to choose from:** (a) enforce small PRs at the gate; (b) warn on size but never block; (c) route by load to cut waiting time; (d) time-box
  first review with escalation; (e) other `[Md to confirm]`.
- **Resolution:** [Md to confirm the mechanism]
- **Trade-off accepted:** `[Md to confirm — what got worse or slower in exchange]`

### 2. Automation vs reviewer judgement
- **Options to choose from:** (a) automation only reports, humans decide everything; (b) automation blocks on objective checks, humans judge the rest;
  (c) automation can approve low-risk changes; (d) other `[Md to confirm]`.
- **Resolution:** [Md to confirm]
- **Trade-off accepted:** `[Md to confirm]`

### 3. Enforcement vs adoption `[Md to confirm whether this conflict applies]`
- **Options to choose from:** (a) hard gates from day one; (b) warn-first, enforce later; (c) per-repo opt-in strictness; (d) other `[Md to confirm]`.
- **Resolution:** `[Md to confirm]`
- **Trade-off accepted:** `[Md to confirm]`

### 4. Owning state vs mirroring the platform `[Md to confirm whether this conflict applies]`
- **Options to choose from:** (a) stateless over the platform API; (b) own database as source of truth; (c) cache/mirror with reconciliation; (d)
  other `[Md to confirm]`.
- **Resolution:** `[Md to confirm]`
- **Trade-off accepted:** `[Md to confirm]`

## 📐 Architecture decisions

- [ADR 0001 — [Md to confirm first key decision]](docs/adr/0001-[md-to-confirm-first-key-decision].md)
  integration]`

---

## 🔐 Security

All items are questions for Md; no security property is claimed until confirmed.

- **Platform credentials:** how does micro-pr authenticate to the hosting platform (GitHub App / OAuth / token), and what scopes/permissions does it
  hold? `[Md to confirm — least privilege?]`
- **Credential storage:** where are tokens/keys stored, and are they encrypted at rest? `[Md to confirm]`
- **Webhook trust:** are incoming webhooks signature-verified, and are replays rejected? `[Md to confirm, if webhooks are used]`
- **Authorisation:** who can change rules, override checks, or bypass the merge gate? `[Md to confirm roles]`
- **Audit:** are overrides, bypasses and gate decisions recorded with actor and reason? `[Md to confirm]`
- **Data exposure:** what PR/code metadata leaves the platform, where is it stored, and who can see it? `[Md to confirm]`
- **Multi-tenancy:** if multiple teams/repos use it, how is their data isolated? `[Md to confirm, if applicable]`

## 🧪 Testing

Test stack, coverage and CI are `[Md to confirm]` — not invented here. Areas Md to confirm coverage for:

- **Check rules:** size/focus and other checks pass/fail correctly on boundary cases (generated files, renames, binaries) `[Md to confirm]`.
- **Routing rules:** reviewer selection is deterministic and respects ownership/availability `[Md to confirm]`.
- **Gate logic:** merge gate opens only when all confirmed conditions hold; stale approvals handled as specified `[Md to confirm]`.
- **Platform integration:** webhook/API handling tested against recorded payloads; duplicate events are idempotent `[Md to confirm]`.
- **Failure modes:** platform API down, checks infrastructure down — behaviour is fail-open or fail-closed as designed `[Md to confirm which]`.
- **E2E:** a full PR lifecycle (open → checks → routing → decision → gate) exercised end to end `[Md to confirm]`.

## 🚀 Deployment & operations

- **Runtime/hosting:** `[Md to confirm where micro-pr runs]`
- **Stack beyond TypeScript:** `[Md to confirm stack: framework, database, queue, hosting]`
- **Release flow:** `[Md to confirm branch/CI/deploy steps]`
- **Onboarding a repo/team:** `[Md to confirm steps and permissions needed]`
- **Configuration:** where rules live (repo file, dashboard, env) and how changes roll out `[Md to confirm]`
- **Backups / restore:** `[Md to confirm, if it owns state]`
- **Environments:** `[Md to confirm staging setup, and how it tests against the platform safely]`

## 📡 Observability & failure handling

Template table: Md to confirm detection and response for each failure, and delete rows that cannot occur in the real design.

| Failure | Detection | Response |
|---|---|---|
| Platform API unavailable / rate-limited | `[Md to confirm]` | `[Md to confirm: retry / queue / fail open / fail closed]` |
| Webhook/event missed or duplicated | `[Md to confirm]` | `[Md to confirm: reconciliation / idempotency]` |
| Checks infrastructure down | `[Md to confirm]` | `[Md to confirm: block merge or allow with warning]` |
| Routed reviewer never responds | `[Md to confirm]` | `[Md to confirm: reminder / escalation / reroute]` |
| Merge gate wrongly blocks or wrongly opens | `[Md to confirm]` | `[Md to confirm: override path and audit]` |
| Rule misconfiguration for a repo | `[Md to confirm]` | `[Md to confirm: validation / rollback]` |

Logging, alerting and uptime tooling specifics are `[Md to confirm]`. Logs must never contain platform tokens.

---

## 📊 Metrics

> Numbers are published only when verified. Placeholders stay until Md confirms them — no invented metrics.

| Metric | Value |
|---|---|
| Median time to first review | `[Md to confirm]` |
| PR size distribution | `[Md to confirm]` |
| Merge rate | `[Md to confirm]` |
| Median open→merge time | `[Md to confirm]` |
| Check failure rate by check | `[Md to confirm]` |
| Gate override / bypass rate | `[Md to confirm]` |
| Reviewer load distribution | `[Md to confirm]` |
| Repos / teams using micro-pr | `[Md to confirm]` |

---

## 📸 Screenshots

| Screen | File | Status |
|---|---|---|
| PR list | `screenshots/01.png` | To capture — sanitised, no real user data |
| Review detail | `screenshots/02.png` | To capture — sanitised, no real user data |
| Checks view | `screenshots/03.png` | To capture — sanitised, no real user data |

Capture checklist (see [screenshots/README.md](screenshots/README.md)):

- [ ] Sanitised screens only: demo/test data, no real names, phone numbers, payments or credentials
- [ ] 1600px wide PNG, browser chrome cropped out, consistent framing
- [ ] Demo repo/PRs only — no real repository, branch or reviewer names

---

## What I'd do next

Roadmap items are `[Md to confirm]`. Before roadmap, the confirmation backlog for this study itself:

- [Md to confirm roadmap items]
- Confirm problem, target users, platform and form factor; collapse the placeholder menus above into facts
- Confirm the first key decision and complete ADR 0001
- Capture the three sanitised screenshots once surfaces are confirmed

---

<sub>Production code is private. Sanitised engineering case study — architecture and decisions only, no client code or data. · [← Miko](../03-miko/README.md) · [All case studies](../README.md) · [Turf →](../05-turf/README.md)</sub>
