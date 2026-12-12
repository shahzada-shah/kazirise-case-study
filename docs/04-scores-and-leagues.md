# 04 · Scores and leagues

The Scores hub covers 15 leagues across 5 sports, with women’s and men’s competitions side by side:

| Sport | Leagues |
| --- | --- |
| Football | Top 25, HBCU, NFL |
| Basketball | College Men, College Women, NBA, WNBA |
| Soccer | NWSL, College Women, College Men, MLS |
| Hockey | NHL, College Men, College Women |
| Volleyball | College Women |

Each league has a table type: a ranked poll, win percentage, a hockey or soccer table. Leagues in season come first, and the Scores tabs follow the day’s games.

**Built to fail quietly.** Scores come from a third-party feed with a short timeout. Any failure shows nothing rather than sample data, and nothing about scores is ever cached. The desktop header loads its scores row after the page and refreshes every 30 seconds while a game is live.

**Minors.** College games show no player names or photos. Pro leagues do.

**Beyond scores.** Combat sports, motorsport (with Holeshot, a women’s motocross list), baseball and every other content category get their own page, chips and a row in the More Sports menu, created from the content itself.
