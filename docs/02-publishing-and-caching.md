# 02 · Publishing and caching

The promise: a publish shows on both desks within 60 seconds. A unit test guards it.

**Three layers, each tied to a publish**

1. **Saved pages, articles only.** An article page is built on its first visit, kept in R2 and reused until a publish clears its tags. Nothing is built at deploy time.
2. **Sanity data cache.** Every read carries tags: the piece, its categories, authors, tags and the home page. One hour backstop, but freshness comes from the webhook.
3. **Edge window.** Public pages are kept at the edge for 20 seconds fresh plus 25 seconds stale-while-revalidate, keyed by deploy.

```mermaid
sequenceDiagram
  participant S as Sanity
  participant W as Webhook
  participant C as R2 caches
  participant I as IndexNow
  S->>W: Publish (bearer secret)
  W->>C: Expire the piece's tags only
  W->>I: Ping the URL
  Note over C: Next visit rebuilds and saves
```

**What is never cached:** search, sign-in, Supabase rows and live scores. A test scans the code and fails if any of them pass a cache tag.

**A bug worth telling.** Published pieces sometimes returned 404. A CDN lag let a 404 be saved for a piece that existed, and a one second revalidate rebuilt saved pages on nearly every visit. The fix: confirm a miss against the live API before deciding 404, keep a 404 for one minute, throw instead of 404 when the API fails, and let the Workers adapter answer saved pages from R2.
