# ADR 0001: Queue AI work, never inline

**Status:** Accepted

## Context
Generation is slow and failure-prone; inline calls would block editors.

## Decision
All AI generation runs in a Redis-backed worker with retry and status.

## Consequences
Editors stay unblocked; queue depth becomes an operational signal to watch.
