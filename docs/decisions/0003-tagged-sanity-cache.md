# Cache Sanity reads by tag, freshness from the webhook

Status: accepted

## Context

Editors expect a publish to show quickly. A time-based cache is either slow to update or expensive.

## Decision

Every Sanity read passes cache tags: the piece, its categories, authors, tags and the home page, with a one hour backstop. The publish webhook expires exactly the tags of the changed piece, including its old category or author if it moved.

## Options weighed

- Purge everything on every publish: simple, but every publish makes the whole site cold.
- Short time-based caching only: no webhook, but either stale pages or high cost.

## Consequences

Freshness never leans on the backstop. A unit test checks which tags each publish clears and that search, Supabase and scores are never cached.

## Where it lives

`nextjs/sanity/cache.ts`, `app/api/indexnow/`, `tests/sanity-cache.test.ts`
