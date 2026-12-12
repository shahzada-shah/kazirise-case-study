# One route map for nav, footer, sitemap and redirects

Status: accepted

## Context

Hard-coded paths drifted: a page could be in the nav but empty, or live but missing from the sitemap.

## Decision

Every route, its live status, its nav and footer placement, its scene filter and its redirects come from one module. A route goes live when it has content, and appears everywhere at once. `href="#"` is forbidden.

## Options weighed

- Paths written inline in components: quick to start, hard to keep honest.

## Consequences

Acceptance tests check the map. Retired paths from the old site redirect from the same list.

## Where it lives

`nextjs/lib/routes.ts`, `nextjs/lib/site.ts`, `docs/ROUTES.md`, `tests/routes.test.ts`
