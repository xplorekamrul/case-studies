# ADR 0001 — Review-first workflow

**Status:** Accepted

## Context

Large pull requests get skimmed, checks run late, and merge decisions lack a clear gate.

## Decision

Order the workflow as checks → review routing → decision → merge gate. A merge requires both passing checks and a recorded review decision.

## Consequences

Review time is spent on changes that already pass automated checks, and every merge decision is attributable. The cost is that a change can wait on checks even when a reviewer is available.
