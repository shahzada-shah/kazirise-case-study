# 08 · System design

A design review view of KAZI RISE: what the system must guarantee, how each kind of data stays consistent, what happens when something it depends on fails, and the trade-offs taken on purpose.

## Request lifecycle

```mermaid
flowchart LR
  R([Reader]) -->|GET| E{Edge cache<br/>fresh or stale?}
  E -->|hit, under 45s| R
  E -->|miss| W[Next.js Worker]
  W -->|article| P{Saved page<br/>in R2?}
  P -->|yes| W
  P -->|no| S[(Sanity reads<br/>cached by tag)]
  S --> W
  W -->|scores| F[Scores feed<br/>4s timeout, no cache]
  W --> E
```

1. The edge worker answers public GETs from the Cache API for 20 seconds, then serves stale for 25 more while it refreshes in the background. Auth, APIs, POSTs and signed-in sessions skip it.
2. On a miss, the Worker answers an article from its saved page in R2 without rendering. Anything else renders, with every Sanity read cached in R2 under tags.
3. Live scores are fetched per request with a short timeout and never cached. They load after the page on desktop, so a slow feed never holds a page.

## Publish path

1. Sanity sends a signed webhook. The route checks the bearer secret in constant time.
2. It merges the piece as it is now with what the webhook says it was, so a piece moved to another sport or author also clears its old listing.
3. It expires exactly those tags: the article, home, each category, author and tag. Nothing else goes cold.
4. It pings IndexNow with the canonical URL.
5. The next visit rebuilds the saved page and keeps it. Edge copies age out within 45 seconds, inside the 60 second budget a unit test guards.


**Quality attributes**

| Quality | Target | How it is met |
| --- | --- | --- |
| Freshness | A publish shows on both desks within 60s | Webhook expires tags at once; edge window is 45s |
| Cost per read | Repeat reads never re-render | Edge cache, saved article pages in R2 |
| Availability | No page waits on an optional service | Timeouts, fail-quiet scores, one hour backstop |
| Privacy | Nothing personal in a shared cache | Bypass rules for auth, APIs, POSTs and sessions |
| Safety | Minors never featured or indexed | Query filters and no-index rules |
| Discoverability | Indexed within minutes of a publish | Canonical URLs, sitemaps, JSON-LD, IndexNow |

**Consistency by data type**

| Data | Cached in | Worst-case staleness |
| --- | --- | --- |
| Article page | R2 saved page, edge | 60s after publish |
| Home, listings | R2 data cache, edge | 60s after publish |
| Authors, categories | R2 data cache, edge | 60s, or 1h if a webhook is missed |
| A missing article (404) | R2, for one minute | 60s |
| Live scores | Never cached | Per request; header refreshes every 30s live |
| Search, accounts, forms | Never cached | Per request |


**When a dependency fails**

| Failure | What readers see | Why |
| --- | --- | --- |
| Sanity unreachable | Cached pages keep serving; unknown paths stay 404; menus fall back to a fixed list | Reads are cached by tag with a backstop; a failed read throws instead of becoming a false 404 |
| Scores feed slow or down | The scores row hides; the page is unaffected | 4 second timeout, failure returns nothing, never sample data |
| Supabase down | Sign-up and newsroom login fail; reading works | Stories and scores never read from Supabase |
| Traffic spike | Repeat requests answered at the edge | 20s fresh plus 25s stale-while-revalidate |
| A publish webhook lost | That piece is stale for up to an hour | The one hour backstop bounds it |
| A new deploy | No old markup is served | Edge entries are keyed by deploy id |

**Trade-offs, and what changes at scale**

- **The edge cache has no global purge.** Entries live per data centre, so freshness is bounded by a short window instead. With a CDN tier that purges by tag, the window could grow and the hit rate with it.
- **Only articles are saved pages.** It is the safest first step. Author and tag pages come next, then listings, then home, each behind the same tag rules.
- **Scores come from a third-party feed.** It fails quiet today. At scale it moves to a licensed feed behind one short-lived shared cache with request coalescing, so a big game night makes one upstream call, not thousands.
- **Two desks duplicate some markup.** That is the price of a phone product that feels native. One shared data layer and screenshot checks keep them in step.

