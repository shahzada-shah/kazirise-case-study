# Two desks: separate phone and desktop designs

Status: accepted

## Context

Phone readers on a sports site move with one thumb between scores, stories and menus. A responsive desktop page squeezed to 390px gave them a narrow version of a layout built for a mouse.

## Decision

The site has two designs. Desktop and tablet (768px and up) is a host with page slots. Phones (below 768px) get their own tree, the `@mobile` parallel route, with a tab bar, a live banner, bottom sheets and swipe rows. Both read the same data layer.

## Options weighed

- One responsive component tree: less code, but every phone change risked the desktop and the phone never felt native.
- A separate phone app: native feel, but a second codebase and a second release process.

## Consequences

Some markup exists twice, on purpose. A change names the desk it touches, and a rule forbids merging a phone and desktop component into one. Content cannot drift because both desks read the same queries.

## Where it lives

`app/(site)/@mobile/`, `components/kr/mobile/m3/`, `components/kr/KrWebsite.tsx`, `docs/MOBILE.md`
