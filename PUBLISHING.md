# Publishing this case study

Steps for putting this folder on GitHub as a public repo. Nothing here is published until you do these.

## 1. Repo

`shahzada-shah/kazirise-case-study`, public. The files sit at the root: `README.md`, `PUBLISHING.md` and `docs/`.

## 2. Fill in the About box (gear icon on the repo page)

- **Description:** Architecture case study of KAZI RISE, an edge-first sports magazine: Next.js 16 on Cloudflare Workers, tag-based caching in R2, Sanity, publish to live in under a minute.
- **Website:** leave empty for now. Once the showcase ships to kazirise.com, set it to https://kazirise.com/showcase and change the three "Watch the demo" links in README.md from docs/readme/tour.mp4 to that URL.
- **Topics:** `nextjs` `react` `typescript` `cloudflare-workers` `sanity` `supabase` `threejs` `edge-computing` `isr` `sports` `media` `case-study` `ai-assisted-development` `system-design` `software-architecture` `caching`

## 3. Social preview

Settings, General, Social preview: upload `docs/readme/social-preview.png` (1280x640).

## 4. Pin it

Your profile, Customize your pins, tick `kazirise-case-study`.

## 5. Make the tour video play inline

GitHub only plays video inline when it is uploaded through its editor:

1. Open `README.md` on GitHub and click the pencil to edit.
2. Drag `docs/readme/tour.mp4` from your computer into the editor where the “Watch the full tour as video” link is. GitHub uploads it and inserts a `user-attachments` URL.
3. Put that URL on its own line (it becomes a player), keep or remove the old link, and commit.

## 6. Contact links

The footer has a commented placeholder for portfolio, LinkedIn and email. Fill it in if you want them public, or leave it out.

## Kept out on purpose

No source code, keys, environment values, internal hostnames, account or project ids, cache bucket names, plan details, team members’ names or private notes. The scores data provider and commercial partners are not named. All screenshots come from the scripted tour on invented sample data.

## Keeping it in step

The README here mirrors the one in the private repo (minus the setup section, plus the deep dives and the note at the top). When either changes, update both.
