# No Next.js middleware

Status: accepted

## Context

The Workers adapter for Next.js 16 does not support middleware.

## Decision

Routes are gated in the page and server action layer: the newsroom checks the session and second factor where it renders and where it writes.

## Options weighed

- Middleware for auth and redirects: the usual Next.js pattern, but it does not run here.

## Consequences

Redirects live in the route map and `next.config.ts`. Each protected surface owns its check, which is easy to read and to test.

## Where it lives

`app/(legacy)/studio/`, `app/actions/`, `lib/auth.ts`
