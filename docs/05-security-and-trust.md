# 05 · Security and trust

| Threat | What stops it |
| --- | --- |
| Secrets reaching the browser | A short, listed set of server files may read private env; client components cannot import the admin client |
| Forged publish webhooks | Bearer secret, constant-time compare, 401 otherwise |
| Newsroom account takeover | Email and password plus TOTP 2FA; every write requires the second factor |
| Form spam and injection | Rate limits, HTML escaping in outgoing mail, upload type and size checks |
| Private data in a shared cache | Edge cache bypasses auth, APIs, POSTs and sessions; tests fail if search, Supabase or scores are cached |
| Minors in coverage | Query filters keep under-18 pieces out of featured slots; no player names or photos for college games; teen pieces never indexed |

**Tested as rules.** Escaping, rate limiting, uploads, minors and no-index rules each have their own test file, so a refactor cannot quietly remove them.
