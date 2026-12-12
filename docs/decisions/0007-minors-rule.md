# Minors rule enforced in queries and tests

Status: accepted

## Context

The magazine covers high school and college sport. Featuring or naming minors is a line the publication does not cross.

## Decision

Pieces marked under 18 never reach featured slots (the queries filter them), college games show no player names or photos, and any piece about teens is never indexed by search engines.

## Options weighed

- Editorial policy alone: depends on every editor remembering every time.

## Consequences

The rule holds even when an editor forgets. Tests cover the query filters and the no-index rule.

## Where it lives

`nextjs/sanity/`, `tests/minors.test.ts`, `tests/noindex.test.ts`
