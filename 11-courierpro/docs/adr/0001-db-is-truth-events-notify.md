# ADR 0001: DB is truth, events notify

**Status:** Accepted

## Context
Socket-only state evaporates on disconnect.

## Decision
Persist first, broadcast second; reconnect = refetch + resume.

## Consequences
Write latency on events; state always recoverable.
