![Miko case study](./assets/hero.svg)

<sub>[← SocialBridge](../02-socialbridge/README.md) · [All case studies](../README.md) · Case study 03 of 12 · [micro-pr →](../04-micro-pr/README.md)</sub>

<p align="center"><img src="./assets/icon.svg" alt="Project icon" width="110"/></p>

# 🤖 Miko

> Personal AI assistant across web, Telegram, Chrome and desktop — bring your own provider

## 🎯 At a glance

| | |
|---|---|
| **Status** | Private · active development |
| **Live** | [Md to confirm live link] |
| **Role** | Solo full-stack — architecture, build, deploy, operate |
| **Stack** | TypeScript · Monorepo · Multi-surface clients · BYO AI provider · Tests/E2E |
| **Users** | Individual users (multi-user), power users |
| **Surfaces** | Web app · Telegram bot · Chrome extension · Desktop client |
| **Provider model** | Bring your own: user-supplied model keys, per-user routing |
| **Core idea** | One memory and tool core; every surface stays thin |
| **Quality** | Unit + E2E test coverage across core and clients |

Miko is a personal AI assistant that refuses two common shortcuts: locking the user to one surface, and locking the user to one model vendor. The
assistant's memory, tools and conversation state live in one shared core; web, Telegram, Chrome and desktop are thin transports onto that core; and
the model itself is whichever provider the user brings a key for.

Numbers marked `[Md to confirm]` are deliberately unpublished until verified; there are no invented metrics in this document.

---

## ⚠️ The problem

An assistant locked to one surface and one model vendor is a demo, not a tool. Miko keeps one memory and tool core while every surface stays thin, and
users bring their own AI provider keys.

Each lock-in breaks a different part of the product:

| Lock-in | How it bites | What the user experiences |
|---|---|---|
| One surface | The assistant is absent where the user actually is — chat app, browser, desktop | Context-switching to "go ask the assistant", so it stops being asked |
| One memory per surface | Each client grows its own history and preferences | The assistant knows you on web and is a stranger on Telegram |
| One model vendor | Pricing, limits, outages and model quality are the vendor's decisions | Costs and capability change without the user choosing anything |
| Platform-paid inference | The operator pays for every user's tokens | Free tiers get throttled; power users are a cost problem instead of the best users |
| Duplicated agent logic | Reasoning, memory and tools reimplemented per client | Behaviour drifts per surface; every fix ships four times |

The last row is the architectural trap. The obvious way to add a Telegram bot to a web assistant is to copy the agent logic into the bot. That works
once. By the fourth surface there are four assistants with four memories and four bug lists. Miko's answer is to make the clients deliberately dumb —
render and transport only — and put everything that makes Miko *Miko* in one core (ADR 0001).

Bring-your-own-provider is the matching economic decision: the user supplies model keys and owns cost and limits, per-user routing decides which
provider answers, and the platform's job becomes memory, tools and surfaces rather than reselling tokens.

---

## 👥 Users & personas

| Persona | Goal | What the system owes them |
|---|---|---|
| **Individual user** | One assistant that remembers them across devices and apps | Same memory, tools and conversation state on every surface |
| **Power user** | Their choice of model, their keys, their limits | BYO provider setup that is clear about cost, limits and errors |
| **Telegram-first user** | Talk to the assistant inside the chat app they already live in | A bot that is a full surface, not a reduced companion |
| **Browser user** | Assistant help in context while browsing | A Chrome extension surface connected to the same core and memory |
| **Desktop user** | Assistant on the machine where work happens | A desktop client with the same brain, not a synced copy of it |
| **Multi-user operator** (the platform) | Many users, strictly separated | Isolation of memory and credentials per user, always |

The defining persona test: a conversation started on one surface and continued on another must feel like one conversation, because underneath, it is.

---

## 🛠️ What was built

### Core
- Shared agent core: memory, tools, conversation state
- BYO provider: user-supplied model keys, per-user routing
- One reasoning/memory implementation serving every surface, so behaviour cannot drift between clients
- Tool calls executed by the core, with the surface only rendering the result
- Multi-user isolation of memory and credentials as a core property, not a per-client feature

### Surfaces
- Web app
- Telegram bot
- Chrome extension
- Desktop client
- Each surface is a thin client: it transports messages and renders replies; it does not own agent logic (ADR 0001)
- Adding a surface means writing a transport, not reimplementing an assistant

### Provider layer
- Per-user provider credentials, encrypted at rest
- Per-user routing: which provider/model answers is the user's configuration
- Provider errors surfaced verbatim with guidance, so a user with their own key can act on their own provider's message

### Quality
- Unit + E2E test coverage across core and clients
- Tests span the core and the surfaces, because a thin client can still break the experience at the transport/render seam
- Monorepo structure so core and clients version and type-check together `[Md to confirm package layout]`

---

## 🧭 Use cases

### UC1 — Continue a conversation on another surface
- **Actor:** Individual user.
- **Flow:** User talks to Miko on web → later messages the Telegram bot → core loads the same memory and conversation state → reply reflects what was
  said on web → user returns to web and the thread is whole.
- **Edge cases:** Same user active on two surfaces at once (state must converge, not fork); a surface disconnects mid-reply (the core's record, not
  the client's, is the truth); identity linking between surfaces must be unambiguous `[Md to confirm account-linking flow]`.

### UC2 — Bring your own provider key
- **Actor:** Power user.
- **Flow:** User supplies their provider key → key is stored encrypted at rest → per-user routing points their requests at their provider → messages
  are answered on their key, at their cost and limits.
- **Edge cases:** Invalid or revoked key (provider error surfaced verbatim with guidance, not a generic failure); key hits provider rate limits (user
  sees their limit, and can change provider); key rotation/removal must take effect without leaking the old key into logs or clients.

### UC3 — Tool-assisted task from any surface
- **Actor:** User on web, Telegram, Chrome or desktop.
- **Flow:** User asks for something requiring a tool → core decides and executes the tool call → result is folded into the reply → surface renders it
  in its own idiom.
- **Edge cases:** Tool fails or times out (core reports failure honestly instead of inventing a result); tool output is large or structured (each
  surface renders it without owning the logic); a tool is unavailable for a user/provider combination `[Md to confirm tool catalogue]`.

### UC4 — Memory that persists and stays private
- **Actor:** Individual user; system enforces isolation.
- **Flow:** Facts and preferences accumulate as memory entries in the core → later conversations on any surface draw on them → another user's memory
  is never visible or influential.
- **Edge cases:** Wrong or stale memory (user needs a way to correct/forget `[Md to confirm memory controls]`); memory growth over time (retrieval
  must stay relevant, not just large); deletion requests must actually delete.

### UC5 — New surface joins the core
- **Actor:** Developer (solo full-stack).
- **Flow:** New thin client implements transport + rendering against the core API → inherits memory, tools, providers and isolation immediately → E2E
  coverage added for the new seam.
- **Edge cases:** Surface constraints (message length, formatting, no rich UI) handled in rendering, never by forking core behaviour; offline
  expectations — network dependency is the accepted cost of a shared core (ADR 0001).

---

## 🏗️ Architecture

![Miko architecture](./assets/architecture.svg)

**Core flow:** Message on any surface → shared core → memory + tools → provider call (user's key) → reply on same surface

| Layer | Responsibility | Key choices |
|---|---|---|
| **Surfaces** | Transport and rendering only: web, Telegram, Chrome, desktop | Thin clients; no agent logic in clients (ADR 0001) |
| **Agent core** | Conversation state, memory, tool execution, reply composition | One implementation for all surfaces |
| **Provider layer** | Per-user routing to the user's provider with the user's key | BYO keys, encrypted at rest; errors surfaced verbatim |
| **Identity & isolation** | Which user is speaking, on which device/surface | Memory and credentials isolated per user |
| **Data** | Users, credentials, conversations, memory entries, tool calls, devices | `[Md to confirm database]` |
| **Repo** | Core and clients developed together | TypeScript monorepo; unit + E2E tests across both |

**Design principles that fall out of the problem:**

- **Thin clients, shared core.** Surface code renders and transports; reasoning lives once.
- **Memory belongs to the user, not the surface.** Continuity across devices is a data-model property, not a sync feature.
- **The user owns the model relationship.** Keys, cost and limits are the user's; the platform owns memory, tools and surfaces.
- **Isolation is structural.** Multi-user separation is enforced in the core where memory and credentials live.
- **Errors tell the truth.** Especially provider errors on the user's own key — verbatim, with guidance.

---

## 🔄 Data flow, step by step

1. **Message in** — the user sends a message on any surface (web, Telegram, Chrome, desktop); the thin client transports it to the core with the
   user's identity and device/surface context.
2. **State load** — the core loads the user's conversation state and relevant memory entries; nothing is read from the client's local history.
3. **Reasoning** — the core composes the request: conversation, memory and available tools.
4. **Provider call** — the request goes to the user's configured provider using the user's own key, per their routing.
5. **Tool execution (if needed)** — tool calls decided by the model are executed by the core, results returned to the model, and the loop continues
   until a reply is ready.
6. **Persistence** — the exchange, any new memory entries and tool-call records are written to the core's store, scoped to the user.
7. **Reply out** — the reply returns to the same surface that asked, rendered in that surface's idiom.
8. **Continuity** — the next message, from any surface, starts at step 2 with the updated state; there is no sync step because there is only one copy.

Failure inside the loop (provider error, tool failure) is reported into the conversation honestly rather than swallowed, because the user owns the
provider relationship and may need to act on it.

---

## 🗂️ Key entities & data model

**Key entities:** User · ProviderCredential · Conversation · MemoryEntry · ToolCall · Device

| Entity | Purpose | Notes |
|---|---|---|
| `User` | The person Miko remembers | Owns memory, credentials, conversations and devices |
| `ProviderCredential` | A user's own provider key and routing choice | Encrypted at rest; never exposed to clients |
| `Conversation` | Thread of exchanges with the core | Surface-agnostic; continued from any client |
| `MemoryEntry` | One remembered fact/preference | User-scoped; retrieved into context by the core |
| `ToolCall` | One tool execution by the core | Recorded with outcome, so failures are inspectable |
| `Device` | A surface instance belonging to a user | Links web/Telegram/Chrome/desktop identities to one user |

The load-bearing modelling decision is that `Conversation` and `MemoryEntry` belong to the `User`, never to a `Device`. Surfaces are interchangeable
precisely because they own nothing.

---

## ⚔️ Engineering conflicts — and how they were resolved

### 1. Many surfaces vs one brain
- **Options considered:** (a) agent logic in each client, synced state; (b) one flagship surface, others as reduced companions; (c) thin clients over
  one shared core.
- **Resolution:** Thin clients, one core; surface code only renders and transports (ADR 0001).
- **Trade-off accepted:** Core API design becomes critical; client features ship slower. Every surface also inherits a network dependency — offline
  mode is limited.

### 2. BYO keys vs support burden
- **Options considered:** (a) platform pays for inference and resells it; (b) one bundled provider for everyone; (c) users bring their own keys with
  per-user routing.
- **Resolution:** Keys encrypted at rest, provider errors surfaced verbatim with guidance.
- **Trade-off accepted:** Users own cost and limits; onboarding must explain keys clearly, and support must distinguish platform bugs from
  provider/account issues.

### 3. Memory usefulness vs memory risk
- **Options considered:** (a) no long-term memory; (b) remember everything verbatim; (c) curated memory entries retrieved into context, user-scoped.
- **Resolution:** Memory entries in the core, drawn into conversations across surfaces, isolated per user.
- **Trade-off accepted:** Stale or wrong memories can colour replies; correction/forgetting controls matter as much as capture `[Md to confirm
  controls]`.

### 4. Multi-user isolation vs development speed
- **Options considered:** (a) single-user first, isolation later; (b) isolation enforced per client; (c) isolation as a core property from the start.
- **Resolution:** Memory and credential isolation enforced in the shared core, so every current and future surface inherits it.
- **Trade-off accepted:** Every core query and tool path carries user scoping; the cost is paid in design discipline, not in a later rewrite.

## 📐 Architecture decisions

- [ADR 0001 — Thin clients, shared core](docs/adr/0001-thin-clients-shared-core.md)

---

## 🔐 Security

- **Credential storage:** user provider keys are encrypted at rest and used server-side in the core; clients never receive them back.
- **User isolation:** memory, conversations and credentials are scoped per user in the core; a surface can only ever act as its authenticated user.
- **Device identity:** each surface/device is linked to a user account, so a Telegram identity and a web login resolve to the same person
  deliberately, not by guesswork `[Md to confirm linking flow]`.
- **Provider error handling:** errors are surfaced verbatim with guidance, without echoing the key or other secrets into messages or logs.
- **Tool safety:** tools execute in the core under the user's scope; a tool call must not reach another user's data `[Md to confirm tool permission
  model]`.
- **Deletion:** removing a key, memory or account must remove the underlying records, not just hide them `[Md to confirm deletion behaviour]`.

## 🧪 Testing

- **Coverage shape:** unit + E2E test coverage across core and clients — both sides of the thin-client seam are tested, not only the core.
- **Core units:** memory retrieval/scoping, conversation state, provider routing, tool-call handling and error surfacing.
- **Surface E2E:** each client (web, Telegram, Chrome, desktop) exercised against the core so transport/render regressions are caught per surface.
- **Isolation tests:** one user's memory and credentials must be unreachable from another user's session, on every surface.
- **Provider failure tests:** invalid key, rate limit and provider outage produce honest, actionable errors on the user's own key.
- Exact test counts and coverage percentages are `[Md to confirm]` — not invented here.

## 🚀 Deployment & operations

- **Structure:** TypeScript monorepo containing the core and the surface clients.
- **Hosting/runtime:** `[Md to confirm deployment target for the core; distribution channels for extension/desktop]`.
- **Release flow:** `[Md to confirm branch/CI/deploy steps]`; core changes must stay compatible with already-installed clients (extension/desktop)
  that update on their own schedule.
- **Provider operations:** new providers are added behind per-user routing; users bring keys, so provider onboarding is code plus guidance, not
  procurement.
- **Backups / restore:** `[Md to confirm backup schedule and last restore test]` — memory is the product, so restore quality is existential.
- **Environments:** `[Md to confirm staging setup]`.

## 📡 Observability & failure handling

| Failure | Detection | Response |
|---|---|---|
| User's provider key invalid/revoked | Provider error on their requests | Surfaced verbatim with guidance; user fixes their key |
| Provider rate limit / outage | Provider errors, per user | Honest in-conversation error; user may switch provider routing |
| Tool call failure | ToolCall record with failed outcome | Core reports failure instead of inventing a result |
| Surface disconnects mid-reply | Client transport error | Core state remains truth; reply visible on reconnect/other surface |
| Memory retrieval misses | User correction / quality review `[Md to confirm]` | Memory controls and retrieval tuning `[Md to confirm]` |
| Cross-user data exposure | Isolation tests; access auditing `[Md to confirm]` | Treated as critical: stop, fix in core, audit scope |

Logging, alerting and uptime tooling specifics are `[Md to confirm]`. Logs must never contain user provider keys.

---

## 📊 Metrics

> Numbers are published only when verified. Placeholders stay until Md confirms them — no invented metrics.

| Metric | Value |
|---|---|
| Active users | `[Md to confirm]` |
| Messages / day | `[Md to confirm]` |
| Tool-call success rate | `[Md to confirm]` |
| Median response latency | `[Md to confirm]` |
| Cross-surface continuity (conversations continued on a second surface) | `[Md to confirm]` |
| Provider mix across users | `[Md to confirm]` |
| Provider-error rate (invalid key / rate limit / outage) | `[Md to confirm]` |

---

## 📸 Screenshots

| Screen | File | Status |
|---|---|---|
| Web chat | `screenshots/01.png` | To capture — sanitised, no real user data |
| Telegram flow | `screenshots/02.png` | To capture — sanitised, no real user data |
| Chrome extension | `screenshots/03.png` | To capture — sanitised, no real user data |
| Provider setup | `screenshots/04.png` | To capture — sanitised, no real user data |

Capture checklist (see [screenshots/README.md](screenshots/README.md)):

- [ ] Sanitised screens only: demo/test data, no real names, phone numbers, payments or credentials
- [ ] 1600px wide PNG, browser chrome cropped out, consistent framing
- [ ] Provider setup shot shows the BYO flow with any key material fully hidden
- [ ] Telegram/web shots use a demo account and demo memory, never a real user's

---

## What I'd do next

Roadmap items are `[Md to confirm]`; candidates implied by the conflicts above, to be confirmed or replaced by Md:

- [Md to confirm roadmap items]
- Deepen memory controls (inspect, correct, forget) so users can govern what Miko remembers
- Publish verified usage/latency metrics once measured over a stable period
- `[Md to confirm: additional surfaces, providers, or tool catalogue growth]`

---

<sub>Production code is private. Sanitised engineering case study — architecture and decisions only, no client code or data. · [← SocialBridge](../02-socialbridge/README.md) · [All case studies](../README.md) · [micro-pr →](../04-micro-pr/README.md)</sub>
