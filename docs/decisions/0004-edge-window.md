# A 45 second edge window keyed by deploy

Status: accepted

## Context

Traffic spikes, such as a big game night, pushed heavy renders over the Worker CPU limit and returned 503s.

## Decision

A small edge worker keeps public GET pages in the Cache API for 20 seconds fresh plus 25 seconds stale-while-revalidate, keyed by URL, the React Server Components headers and the deploy id. Studio, auth, APIs, POSTs and signed-in sessions bypass it.

## Options weighed

- Purge the edge on publish: entries live per data centre, so a global purge needs another API and plan.
- Longer windows: cheaper, but breaks the one minute publish promise.

## Consequences

Each deploy starts a fresh edge cache, so a release never serves old markup. The window is short enough to fit the 60 second publish budget.

## Where it lives

`nextjs/worker/edge-worker.ts`, `nextjs/lib/edgeCache.ts`, `tests/edgeCache.test.ts`
