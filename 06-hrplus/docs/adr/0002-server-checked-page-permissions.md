# ADR 0002: Server-checked page permissions

**Status:** Accepted

## Context
UI-only hiding leaks data through APIs.

## Decision
Every page/API checks the same permission map.

## Consequences
More checks to maintain; one model everywhere.
