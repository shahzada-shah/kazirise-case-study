# 07 · Leading AI coding agents

One developer directs AI coding agents on the code and owns every merge. The agents never write or edit the magazine's stories; writers and editors do.

**The rules file.** `AGENTS.md` is the agents’ operating manual: commands, where things live, and hard rules. Examples: no em dashes or emoji glyphs in copy, tooltips through one themed component, routes only from the route map, secrets server-only, no middleware, two desks never merged, and exactly what may be cached.

**Small pull requests.** 43 merged PRs in seven weeks, each with screenshots of both desks. Agents open PRs; they never merge.

**Hard boundaries.** Every push to `main` is a production deploy, so nothing reaches `main` without the owner’s go-ahead. Studio deploys and settings changes also wait for a yes.

**Memory between sessions.** Decisions, incidents and the owner’s preferences are written down as they happen, so the next session does not ask again or undo a choice.

**Rules become tests.** When a rule matters, such as the minors rule or the cache list, it gets a test, so an agent cannot break it without CI failing.
