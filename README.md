<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/logo-white.png" />
  <img src="docs/readme/logo-ink.png" alt="KAZI RISE" height="72" />
</picture>

### Sports without permission

An independent sports magazine from New York City, built and run as a product.<br/>
Women’s and men’s leagues, combat, motorsport and baseball, with live scores on every page.<br/>
Next.js on Cloudflare’s edge, Sanity for content, a publish that goes live everywhere in under a minute.

<p>
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-0a0c0e?style=flat-square&labelColor=8a1c32" />
  <img alt="React 19" src="https://img.shields.io/badge/React-19-0a0c0e?style=flat-square&labelColor=8a1c32" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-0a0c0e?style=flat-square&labelColor=8a1c32" />
  <img alt="Cloudflare Workers" src="https://img.shields.io/badge/Cloudflare-Workers%20%C2%B7%20R2-0a0c0e?style=flat-square&labelColor=8a1c32" />
  <img alt="Sanity" src="https://img.shields.io/badge/Sanity-content-0a0c0e?style=flat-square&labelColor=8a1c32" />
  <img alt="Tests" src="https://img.shields.io/badge/tests-461%20unit%20%C2%B7%20e2e-0a0c0e?style=flat-square&labelColor=8a1c32" />
</p>

### [Watch the demo](docs/readme/tour.mp4)

<a href="docs/readme/tour.mp4"><img src="docs/readme/hero.gif" alt="The KAZI RISE product tour, architecture chapter: requests travel from the reader through the edge worker to the Next.js Worker, R2 caches, Sanity and the scores feed" width="960" /></a>

<sub>The self-playing product tour at <code>/showcase</code>, chapter 5 of 7: where each request is answered. Sample data only. <a href="docs/readme/tour.mp4">Watch the full tour (2 minutes)</a>.</sub>

[Numbers](#by-the-numbers) · [Why](#why-it-exists) · [Tour](#the-tour) · [Architecture](#architecture) · [System design](#system-design) · [Publishing](#publish-to-live-in-under-a-minute) · [Two desks](#two-desks-one-data-layer) · [Security](#security-and-trust) · [How it was built](#how-it-was-built) · [Decisions](#key-decisions) · [Deep dives](#deep-dives)

</div>

---

> [!NOTE]
> This is the public case study for KAZI RISE. The source code is private; this repo holds the write-up, deep dives, decision records and images. A code walkthrough is available on request.

## By the numbers

<table>
  <tr>
    <td align="center" width="25%"><h2>43</h2><sub>merged pull requests<br/>Oct. 6 to Nov. 26, 2026</sub></td>
    <td align="center" width="25%"><h2>210</h2><sub>commits on main<br/>171 of them in November</sub></td>
    <td align="center" width="25%"><h2>36k</h2><sub>lines of app TypeScript and CSS<br/>generated and legacy code excluded</sub></td>
    <td align="center" width="25%"><h2>461</h2><sub>unit tests in 51 files<br/>plus 3 Playwright end-to-end suites</sub></td>
  </tr>
  <tr>
    <td align="center"><h2>15</h2><sub>leagues on the Scores page<br/>women’s and men’s, 5 sports</sub></td>
    <td align="center"><h2>17</h2><sub>public route templates<br/>plus 17 page slots and 10 phone views</sub></td>
    <td align="center"><h2>60s</h2><sub>publish to live, every desk<br/>guarded by a unit test</sub></td>
    <td align="center"><h2>10</h2><sub>runtime dependencies<br/>three.js is the heaviest</sub></td>
  </tr>
</table>

<sub>How these were counted: merged PRs from GitHub search (<code>is:pr is:merged</code>); commits with <code>git rev-list --count main</code>; lines with <code>wc -l</code> over tracked <code>.ts .tsx .css .mjs</code> files in <code>nextjs/</code>, without the generated design template, the legacy pages, the tests and this tour; tests from <code>vitest run</code>; leagues from <code>components/kr/mobile/m3/leagues.ts</code>; dependencies from <code>package.json</code>.</sub>

## Why it exists

Sports media has two speeds: big outlets that cover the same few leagues, and fan pages that cover everything badly. KAZI RISE is a magazine with a street voice that treats women’s leagues, combat and motorsport as front page news, and it has to feel as fast and as finished as the big outlets.

<table>
  <tr>
    <td width="25%" valign="top"><b>Every league, one desk</b><br/><sub>College and pro, women’s and men’s, in the header’s live scores row and on the home page.</sub></td>
    <td width="25%" valign="top"><b>Editors publish, the site follows</b><br/><sub>One publish in Sanity clears only the pages it touched and pings search engines. Live everywhere within 60 seconds.</sub></td>
    <td width="25%" valign="top"><b>A real phone product</b><br/><sub>Below 768px a separate phone design takes over: tab bar, live banner, bottom sheets.</sub></td>
    <td width="25%" valign="top"><b>Fast on a small budget</b><br/><sub>Runs on Cloudflare Workers with an R2 page cache and a 45 second edge window.</sub></td>
  </tr>
</table>

## The wider story

The same parts make a sports publishing platform, not just one magazine. What exists today and what each use would need:

| Use | Parts it reuses | Status |
| --- | --- | --- |
| Independent sports magazine | Everything here | **Live** at kazirise.com |
| Sister titles on the same stack | Sanity schema, route map, two desks, cache layer | Same parts, needs a second Sanity dataset and theme |
| League or conference site | Scores hub, standings, match sheets, category pages | Same parts, needs a licensed data feed |
| Newsletter-led publication | Sign-up flow, Supabase rows, email sender | Sign-up is live; sending needs a verified mail domain |
| Creator video desk | Watch row, Sanity video documents, embeds | Live for a curated row; uploads not built |

## The tour

The demo at `/showcase` ([video](docs/readme/tour.mp4)) plays the product on its own in seven chapters: a pretend pointer hovers, clicks menus and switches leagues, and an animated system diagram shows where each request is answered. Every frame is a pure function of time, so it never drifts, and 21 unit tests check its clock.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/readme/tour-01-leagues.jpg" alt="Desktop home with the live scores row on pro leagues and the basketball rail" /><br/><b>Every league, one desk.</b> The scores row switches between college and pro, women’s and men’s.</td>
    <td width="50%" valign="top"><img src="docs/readme/tour-02-scores.jpg" alt="Phone Scores page with a match sheet open, next to the league map" /><br/><b>Women’s and men’s leagues, side by side.</b> 15 leagues, each with standings or a poll and a match sheet.</td>
  </tr>
  <tr>
    <td valign="top"><img src="docs/readme/tour-03-motorsport.jpg" alt="Motorsport page with the Holeshot women's motocross list" /><br/><b>Combat, motocross and MLB.</b> Every content category gets a page, chips and a More Sports row.</td>
    <td valign="top"><img src="docs/readme/tour-04-kit-room.jpg" alt="Kit Room with three football helmets, one turning in 3D" /><br/><b>The Kit Room, in 3D.</b> A three.js helmet that turns under the pointer, loaded once for every card.</td>
  </tr>
  <tr>
    <td valign="top"><img src="docs/readme/tour-06-publish.jpg" alt="Editor publishing a piece, with lanes for webhook, cache tags, IndexNow, saved page and edge window" /><br/><b>Publish to live in under a minute.</b> The tags shown are computed by the site’s own webhook code.</td>
    <td valign="top"><img src="docs/readme/tour-07-phone.jpg" alt="Phone Sports grid with the live banner and tab bar" /><br/><b>A phone site, not a squeezed page.</b> Live banner, tab bar and bottom sheets.</td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%"><img src="docs/readme/more-sports-menu.jpg" alt="Desktop header with the More Sports menu open" /></td>
    <td width="33%"><img src="docs/readme/baseball.jpg" alt="Baseball category page" /></td>
    <td width="33%" align="center"><img src="docs/readme/phone-scores.jpg" alt="Phone match sheet with the line score" height="260" /></td>
  </tr>
</table>

<sub>All screenshots come from the scripted tour with invented teams, scores and bylines. No real athletes, photos or live data.</sub>

## Architecture

<img src="docs/readme/tour-05-architecture.jpg" alt="Animated system diagram from the tour: reader, edge worker, Next.js on Workers, R2 saved pages and data cache, Sanity, scores feed, Supabase and IndexNow" />

<sub>Chapter 5 of the tour animates this: an edge hit, an edge miss answered from a saved page, live scores skipping every cache, and a publish expiring only its own tags.</sub>

```mermaid
flowchart LR
  R([Reader]) --> E[Edge worker<br/>Cache API, 20s + 25s SWR]
  E -->|miss| N[Next.js 16 on Workers<br/>OpenNext]
  N --> P[(R2 saved pages<br/>articles only)]
  N --> C[(R2 data cache<br/>Sanity reads by tag)]
  C --> S[Sanity content lake]
  N --> U[Supabase<br/>auth, forms, sign-ups]
  N --> F[Scores feed<br/>never cached, short timeout]
  S -. publish webhook .-> W[Webhook route<br/>signed]
  W --> C
  W --> P
  W --> I[IndexNow]
```

<table>
  <tr>
    <td width="50%" valign="top">

**Stack**

| Layer | Choice |
| --- | --- |
| App | Next.js 16 App Router, React 19, TypeScript strict |
| Styling | Tailwind 4 plus design tokens in CSS |
| Hosting | Cloudflare Workers via OpenNext, R2, Durable Objects |
| Content | Sanity (GROQ), standalone Studio |
| Data | Supabase (Postgres, auth with TOTP 2FA) |
| 3D | three.js with meshopt-compressed glTF |
| Tests | Vitest, Playwright |

</td>
    <td width="50%" valign="top">

**Design system**

| Token | Value |
| --- | --- |
| Display | Alfa Slab One, self-hosted |
| Text | IBM Plex Sans, variable 400 to 700 |
| Labels and data | IBM Plex Mono |
| Ink | `#0a0c0e` to `#f4f6f7` |
| Signal red | `#8a1c32`, `#d0384f` |
| Shape | Cut corners, 4 to 18px |
| Motion | 150 to 450ms, one easing curve |

</td>
  </tr>
</table>

## System design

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

## Publish to live in under a minute

```mermaid
sequenceDiagram
  participant Ed as Editor
  participant S as Sanity
  participant W as Webhook route
  participant R2 as R2 caches
  participant IX as IndexNow
  participant Rd as Reader
  Ed->>S: Publish piece
  S->>W: POST, bearer secret
  W->>W: Constant-time check, merge old and new category, author, tags
  W->>R2: Expire tags: article, home, category, author, tag
  W->>IX: Ping the canonical URL
  Rd->>R2: First visit after publish
  R2-->>Rd: Fresh build, saved for the next reader
  Note over Rd: Old edge copies age out within 45s
```

Three cache layers, each tied to a publish: saved article pages in R2, Sanity reads cached by tag, and a short edge window. A publish clears only the tags it touched, so the rest of the site stays warm. A unit test guards the 60 second promise, and another guards the list of things that must never be cached: search, sign-in, Supabase rows and live scores.

## Two desks, one data layer

```mermaid
flowchart TB
  D[Shared data layer<br/>lib/ and sanity/] --> DT[Desktop desk, 768px and up<br/>host with 17 page slots]
  D --> PH[Phone desk, below 768px<br/>@mobile slot, 10 phone views]
  DT --> X[Same stories, scores and categories]
  PH --> X
```

The phone site is its own product, not the desktop page squeezed down. Both desks read the same data, so content never drifts, and a change to one desk never restyles the other. This is a written rule for every contributor, human or agent.

## Security and trust

| Threat | What stops it |
| --- | --- |
| Secrets reaching the browser | Only a short, listed set of server files may read private env; client code cannot import the admin client |
| Forged publish webhooks | Bearer secret checked with a constant-time compare; 401 otherwise |
| Newsroom account takeover | Email and password plus TOTP 2FA; every write requires the second factor |
| Form spam and injection | Rate limits, HTML escaping in outgoing mail, upload type and size checks |
| Private data in a shared cache | Edge cache bypasses auth, APIs, POSTs and sessions; a test fails if search, Supabase or scores are ever cached |
| Minors in coverage | Queries filter under-18 pieces out of featured slots, college games show no player names or photos, and teen pieces are never indexed |
| A stale 404 for a published piece | A 404 is only saved after the live API confirms the piece is missing, and for one minute |

**Real bugs found and fixed**

- **Traffic 503s.** Heavy server renders hit the Worker CPU limit under load. Fixed by an edge cache in front of every public page, keyed by deploy so a release never serves old markup.
- **Published pieces that 404’d.** A CDN lag let a 404 get saved for a piece that existed, and a one second revalidate rebuilt pages on nearly every visit. Fixed by confirming misses against the live API, a one minute 404 and R2 cache interception.
- **A banner that would not move.** On one phone the live banner stood still. The cause was a site-level reduce motion switch left on; the switch was removed and the banner rebuilt.
- **Stories opening under the header.** Next.js focus handling scrolled new pages 78px down on phones. Fixed with a scroll margin on the phone page root.

## How it was built

One developer, leading AI coding agents on the code, shipping small pull requests to a live site. The agents build the software only. Every story on KAZI RISE is reported, written and edited by the magazine's writers and editors.

- **Velocity.** 43 merged PRs in seven weeks, 171 commits in November alone.
- **CI on every push and PR.** Lint, typecheck, 461 unit tests, a production Next build, and Playwright end-to-end tests.
- **A rules file agents must follow.** `AGENTS.md` holds the hard rules: no em dashes or emoji glyphs in copy, routes only from the route map, secrets server-only, no middleware, two desks never merged, and what may and may not be cached.
- **Hard boundaries.** Every push to `main` is a production deploy, so agents work on branches and never merge. The owner reviews screenshots, then merges.
- **Tests for the rules, not just the code.** Minors, no-index rules, cache tags, saved pages and hidden routes all have their own test files.

<details>
<summary><b>Build log</b></summary>

| When | What shipped |
| --- | --- |
| Oct. 6 | SEO base: canonical tags, JSON-LD, sitemap; deployable Studio |
| Nov. 1 | Home page from Sanity, story template hero, weekly column rail, read times removed |
| Nov. 2 | Route map with live status and acceptance tests; edge cache |
| Nov. 3 | New brand and site: design migration plus Sanity wiring, Kit Room, scores |
| Nov. 4 | SEO setup, author pages, IndexNow, old site retired, per-route share cards |
| Nov. 6 | Design system pass, new logo, self-hosted fonts, phone design |
| Nov. 16 | Pages for every category, More Sports menu, phone revision 3 |
| Nov. 17 | Phone banner, Scores tabs that follow the day’s games, page transitions |
| Nov. 20 | Desktop header with live scores row, Tailwind 4, R2 data cache |
| Nov. 23 | Saved article pages in R2, no stale 404s |
| Nov. 26 | Phone live strip and header search |
| Dec. 1 | Monthly editions on the banner and ticker |

</details>

## Key decisions

| Decision | Why | Record |
| --- | --- | --- |
| Separate phone and desktop designs | A phone reader wants a tab bar and sheets, not a narrow desktop page | [ADR 0001](docs/decisions/0001-two-desks.md) |
| Save article pages only | Articles are most traffic and change rarely; scores and search must stay live | [ADR 0002](docs/decisions/0002-saved-article-pages.md) |
| Cache Sanity reads by tag, freshness from the webhook | Clear exactly what changed, keep everything else warm | [ADR 0003](docs/decisions/0003-tagged-sanity-cache.md) |
| A 45 second edge window keyed by deploy | Absorbs traffic spikes without a purge API | [ADR 0004](docs/decisions/0004-edge-window.md) |
| No Next.js middleware | Not supported by the Workers adapter; gate in pages and actions | [ADR 0005](docs/decisions/0005-no-middleware.md) |
| One route map for nav, footer, sitemap and redirects | A route goes live when it has content, everywhere at once | [ADR 0006](docs/decisions/0006-route-map.md) |
| Minors rule enforced in queries and tests | Protection that does not depend on an editor remembering | [ADR 0007](docs/decisions/0007-minors-rule.md) |
| Scores that fail to “nothing to show” | A slow feed must never slow or break a page | [ADR 0008](docs/decisions/0008-scores-fail-quiet.md) |

## Status and next

- **Live:** the magazine, scores hub, category pages, Kit Room, author pages, phone site, SEO and IndexNow.
- **Next:** newsletter delivery on a verified mail domain, a licensed scores feed, an image pipeline in the newsroom, and moving more pages onto the saved page cache one at a time.

## Deep dives

| | |
| --- | --- |
| [00 · Overview](docs/00-overview.md) | What the product is, for readers and editors |
| [01 · Architecture](docs/01-architecture.md) | Stack, page composition, design handoffs |
| [02 · Publishing and caching](docs/02-publishing-and-caching.md) | Three cache layers and the 60 second promise |
| [03 · Two desks](docs/03-two-desks.md) | Why the phone site is its own design |
| [04 · Scores and leagues](docs/04-scores-and-leagues.md) | 15 leagues, women’s and men’s, failing quietly |
| [05 · Security and trust](docs/05-security-and-trust.md) | Threats and what stops them |
| [06 · Quality and testing](docs/06-quality-and-testing.md) | CI gates, test coverage, real bugs |
| [07 · Leading AI coding agents](docs/07-working-with-ai-agents.md) | Rules file, small PRs, hard boundaries |
| [08 · System design](docs/08-system-design.md) | Request lifecycle, consistency, failure modes, trade-offs |
| [Decisions](docs/decisions/README.md) | Eight short decision records |

---

<div align="center">
<sub>Built by <a href="https://github.com/shahzada-shah">@shahzada-shah</a>
<!-- Portfolio: https://... · LinkedIn: https://... · Email: ... -->
<br/>© 2026 KAZI RISE. All rights reserved.</sub>
</div>
