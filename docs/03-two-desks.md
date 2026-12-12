# 03 · Two desks, one data layer

Below 768px the phone design takes over. It is a separate product, not the desktop page squeezed down.

| | Desktop, 768px and up | Phone, below 768px |
| --- | --- | --- |
| Navigation | Header with nav, More Sports menu, search and Subscribe | Floating tab bar: Home, Sports, K, Scores, Menu |
| Scores | Live scores row in the header, college and pro | Live banner and a full Scores hub with match sheets |
| Menus | Drop-down menus | Bottom sheets |
| Lists | Rails with arrows | Swipe rows and card grids |

**The rule.** Never merge a phone and desktop component into one responsive component, and never restyle one desk as a side effect of work on the other. Both desks read the same queries, so stories, scores and categories cannot drift.

**How it is checked.** Each phone revision is checked by comparing desktop screenshots before and after. After phone revision 5, all 21 desktop pages were pixel-identical.
