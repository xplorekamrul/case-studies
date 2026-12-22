![micro-pr case study](./assets/hero.svg)

<sub>[← Miko](../03-miko/README.md) · [All case studies](../README.md) · Case study 04 of 12 · [Turf →](../05-turf/README.md)</sub>

<p align="center"><img src="./assets/icon.svg" alt="micro-pr icon" width="110"/></p>

# micro-pr

> Pull-request workflow tool — small, focused, review-first

## At a glance

| | |
|---|---|
| **Status** | Private · in development |
| **Role** | Solo full-stack — architecture, build, deploy, operate |
| **Stack** | TypeScript |
| **Core idea** | Small, focused, review-first pull requests |

## The problem

Large, unfocused pull requests are hard to review well. Reviewers skim, defects slip through, and merge decisions happen without a clear gate. micro-pr is built around the opposite discipline: keep changes small, run checks early, route review deliberately, and merge only when the gate is satisfied.

## Core flow

PR opened → checks → review routing → decision → merge gate

1. **Intake** — a pull request enters the workflow.
2. **Checks** — size, focus and automated checks are evaluated before human review time is spent.
3. **Review routing** — the change is routed to a reviewer instead of waiting unowned.
4. **Decision** — approve or request changes, recorded against the change.
5. **Merge gate** — merging requires checks and decision to agree; neither alone is enough.

## Architecture

![micro-pr architecture](./assets/architecture.svg)

| Layer | Responsibility |
|---|---|
| **Clients** | Web UI for authors and reviewers |
| **Service** | PR workflow engine — checks, routing, decision, gate |
| **Integrations** | GitHub API |
| **Data** | Review state store |

## Engineering conflicts

| Conflict | Resolution | Trade-off accepted |
|---|---|---|
| Speed of merging vs quality of review | Checks run before review; gate requires both | A change can wait on a failing check even when a reviewer is ready |
| Strict size limits vs legitimate large refactors | Focus is evaluated as a signal, not only a hard block | Judgement is still needed for exceptional changes |
| Automated routing vs reviewer availability | Routing is explicit state, visible to author and reviewer | Unavailable reviewers must be re-routed rather than silently skipped |

## Architecture decisions

- [ADR 0001 — Review-first workflow](docs/adr/0001-review-first-workflow.md)

## Security

- Platform tokens stay server-side, never in the client.
- Merge-gate decisions are recorded, so an override is attributable.

## Metrics

Unverified numbers are deliberately unpublished.

## Roadmap

- Further hardening based on production feedback and measured bottlenecks.
