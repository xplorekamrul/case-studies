# ADR 0001: Thin clients, shared core

**Status:** Accepted

## Context
Duplicating agent logic per surface guarantees drift.

## Decision
All reasoning/memory in core; clients are transports.

## Consequences
Network dependency for every surface; offline mode is limited.
