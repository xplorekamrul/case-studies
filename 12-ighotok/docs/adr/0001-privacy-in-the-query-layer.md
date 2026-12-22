# ADR 0001: Privacy in the query layer

**Status:** Accepted

## Context
Filtering in UI code leaks through APIs.

## Decision
Every read passes field-level visibility rules server-side.

## Consequences
Slower queries to optimise; privacy is structural.
