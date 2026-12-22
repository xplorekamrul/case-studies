# ADR 0001: State machine for money

**Status:** Accepted

## Context
Payment states edited ad-hoc caused reconciliation pain in similar systems.

## Decision
Booking/payment transitions are explicit, logged, and irreversible where money moved.

## Consequences
More states to test; audit comes free.
