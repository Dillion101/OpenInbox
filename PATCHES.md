# PATCHES: what the `aces` branch carries beyond upstream

`main` = `upstream/main` exactly. `aces` = `main` + the rows below. Update this file every time you rebuild `aces`.
When upstream merges a PR, delete its row: it now arrives through `main`.

| PR / branch | Taken at commit | Upstream status | Why ACES needs it |
|---|---|---|---|
| #55 hono security update | `c0900ce` | open | security fixes |
| #56 authorization tests | `d2f1679` | open | proves members can't read others' mail |
| #48 R2 with the token's S3 keys | – | open · **skipped 1 Dec: conflicts with main** (IntegrationsPage, admin routes, storage test) | set up R2 by hand instead (file 05, step 5.2) |
| #8 Inbox API, per-user keys | `0ba8d01` | open | lets the ACES office create player inboxes later |
| #53 Connect a phone by QR code | `5cf2f0f` | open | easy onboarding for players |
| #58 Admin access for phones | `5699b1c` | open | managing from a phone |
| `feat/receive-only-members` (ours) | `________` | not started | hide Compose/Reply for receive-only users |
| `feat/provisioning-api` (ours) | `________` | not started | create or disable a player inbox from ACES |

## Monthly update routine
```bash
git fetch upstream
git switch main && git merge --ff-only upstream/main && git push origin main
git switch -c aces-next main
# merge again only the rows still "open" above, in the same order, testing after each
npm ci && npm run lint && npm run typecheck && npm test && npm run build
git branch -f aces aces-next && git push -f origin aces
git branch -D aces-next
```
Cloudflare redeploys automatically when `aces` changes (way A in file 3).
