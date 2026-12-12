# 01 · Architecture

```mermaid
flowchart LR
  R([Reader]) --> E[Edge worker<br/>Cache API]
  E -->|miss| N[Next.js 16 on Workers]
  N --> P[(R2 saved pages)]
  N --> C[(R2 data cache)]
  C --> S[Sanity]
  N --> U[Supabase]
  N --> F[Scores feed]
```

| Layer | Choice | Why |
| --- | --- | --- |
| Framework | Next.js 16 App Router, React 19, TypeScript strict | Server components and parallel routes fit a slot-based magazine layout |
| Runtime | Cloudflare Workers via OpenNext | Global edge, low cost, R2 and Durable Objects for caching |
| Content | Sanity with GROQ queries | Structured content, a good editor, webhooks on publish |
| Accounts and forms | Supabase (Postgres, auth with TOTP 2FA) | One place for newsroom accounts, sign-ups and submissions |
| Styling | Tailwind 4 and design tokens in CSS | Tokens shared by both desks |
| 3D | three.js, meshopt-compressed glTF | One model, loaded once, shared by every card |

**Page composition.** The desktop site is one host component with named slots. Each section of the home page and each listing is a parallel route that fills a slot, so sections load and stream independently and can be swapped without touching the host.

**Design handoffs.** Design files are converted to components by a script, and the generated template is never edited by hand. Real data replaces sample sections one slot at a time.

**No middleware.** The Workers adapter does not support it, so protected surfaces check the session where they render and where they write.
