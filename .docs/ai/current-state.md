# Current State

> Updated at the end of every work session. Read this first.

## Retired (2026-12-05)

This repo is no longer the landing page. The canonical page is `site/` in
`TaylorFinklea/harness-deck`, served at https://harnessdeck.finklea.dev/
(see that repo's `.docs/ai/decisions.md`, 2026-12-05).

- `index.html` is a redirect stub to the domain; `CNAME` was removed so GitHub
  Pages releases the custom domain for the harness-deck repo to claim.
- After the move, archive this repo (or turn its Pages off).

## Still open (Cloudflare dashboard, human-only)

- SSL/TLS → Overview: encryption mode **Full** (not Full (strict): the origin
  presents GitHub's `*.github.io` cert while proxied).
- SSL/TLS → Edge Certificates: **Always Use HTTPS**.
