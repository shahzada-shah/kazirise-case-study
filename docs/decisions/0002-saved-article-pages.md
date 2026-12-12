# Save article pages only

Status: accepted

## Context

Server rendering every request on Workers cost CPU on the pages read most: articles. Scores, search and sign-in must stay live.

## Decision

Article pages are saved on their first visit, kept in R2 and reused until a publish clears their tags (on-demand ISR, nothing built at deploy time). No other dynamic page is saved without the owner's OK, and never one that shows scores, search, sign-in or account data.

## Options weighed

- Save every page: cheapest, but live scores and personal data would go stale or leak.
- Prerender every article at deploy: slow deploys that grow with the archive.

## Consequences

A missing article is only saved as a 404 after the live API confirms it, and only for one minute. A test lists the saved routes, and a script proves clearing against a local Workers preview.

## Where it lives

`app/(site)/articles/`, `open-next.config.ts`, `tests/saved-pages.test.ts`
