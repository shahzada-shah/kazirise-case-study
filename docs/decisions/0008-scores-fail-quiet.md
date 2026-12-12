# Scores that fail to nothing to show

Status: accepted

## Context

Live scores come from a third-party feed the site does not control. A slow or broken feed must not slow or break a page.

## Decision

Every scores request has a short timeout and returns nothing on failure, never sample data. Scores are fetched per request and never cached. The header loads its scores row after the page, and refreshes every 30 seconds while a game is live.

## Options weighed

- Cache scores briefly: fewer requests, but stale scores during live games.
- Server-render scores into every page: simpler, but every page waits on the feed.

## Consequences

A feed outage hides the scores row and nothing else. Moving to a licensed feed is on the roadmap.

## Where it lives

`nextjs/lib/scores/`, `components/kr/header/`, `tests/scores.test.ts`
