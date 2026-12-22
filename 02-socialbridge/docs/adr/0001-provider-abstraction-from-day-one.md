# ADR 0001: Provider abstraction from day one

**Status:** Accepted

## Context
Retrofitting multi-provider support after launch is a rewrite.

## Decision
All model calls go through one typed interface with fallback.

## Consequences
Slightly slower first feature; provider swaps become configuration.
