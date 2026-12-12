# 06 · Quality and testing

**Gates on every push and pull request:** lint, typecheck, unit tests, a production Next.js build, and Playwright end-to-end tests that load the site’s routes.

**Numbers:** 461 unit tests in 51 files, plus three Playwright suites (routes, smoke and visual). About 4,700 lines of test code against about 36,000 lines of app code.

**What the unit tests cover:** the pure logic. Cache tags and the 60 second publish budget, saved page rules, the route map, SEO JSON-LD, scores parsing, search, the minors and no-index rules, security helpers, editions, and the product tour’s clock and architecture diagram.

**Real bugs found and fixed**

- Heavy server renders hit the Worker CPU limit under load. An edge cache keyed by deploy fixed it.
- Published pieces returned 404 after a CDN lag saved a miss. See [02](02-publishing-and-caching.md).
- A phone live banner stood still on one device. The cause was a site-level reduce motion switch left on. The switch was removed.
- Phone stories opened 78px under the header because of framework focus handling. A scroll margin fixed it.
