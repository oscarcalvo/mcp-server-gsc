# GSC MCP — read-only Google Search Console for Claude Code

A **vendored, audited, trimmed fork** of
[`ahonn/mcp-server-gsc`](https://github.com/ahonn/mcp-server-gsc) that gives an AI
assistant (Claude Code) **read-only** access to Google Search Console: search
analytics (queries, pages, clicks, impressions, CTR, position), URL inspection,
and sitemap listing.

Run from a locally built `dist/` instead of `npx @latest`, so nothing
auto-updates into the credential path without review — the upstream README's
`npx` instructions do **not** apply here.

> **Read-only by construction.** Two independent guards:
> 1. Only the `webmasters.readonly` scope is wired (`src/search-console.ts`) —
>    hardcoded, so any write call fails at the credential layer.
> 2. The one write-capable tool (`submit_sitemap`) is removed from both the tool
>    surface and the service class. It cannot change anything in Search Console.

## Changes on top of upstream

Held on the `patch/read-only-minimal` branch (`git log upstream/master..HEAD`):

1. **Removed the Cloudflare Workers "remote" variant** — deleted `src/remote.ts`,
   `wrangler.toml`, `smithery.yaml`, `Dockerfile`, `devenv.*`, and the `hono` /
   `@hono/mcp` / `wrangler` dependencies. Only the local **stdio** server is used;
   the remote HTTP variant was unused. This also drops the `path-to-regexp` and
   `qs` advisories that came in through `hono`.
2. **Removed the dead `@google-cloud/local-auth` dependency** — declared but never
   imported anywhere in `src/`.
3. **Pinned `uuid` ≥ 11.1.1 via `overrides`** — resolves the `gaxios → uuid`
   advisory (GHSA-w5hq-g745-h8pq). Kept `googleapis` at `^146` on purpose: its
   `173` major changed the auth-client types and broke the vendored
   `as *_v3.Options` casts; `146` + the `uuid` override keeps the build green.
   Result: `npm audit --omit=dev` → **0 vulnerabilities**.
4. **Pruned the `submit_sitemap` tool** — see the read-only note above.

Net effect: dependency tree shrank from ~183 to ~143 packages; 7 read-only tools.

## Auth model — service account

Search Console supports **service accounts**, so this uses one (no interactive
OAuth flow). You need:

- A GCP project with the **Google Search Console API** enabled.
- A service-account JSON key for that project.
- That service account added as a **user** on your Search Console property.

## One-time setup

### 1. Google Cloud
Enable the **Google Search Console API** and create a service account with a JSON
key (or reuse an existing service account, e.g. one already used for the GA4 Data
API — enabling the GSC API on the same project is enough).

### 2. Search Console
Add the service-account email (`…@….iam.gserviceaccount.com`) as a **user** on the
property: Search Console → property → **Settings → Users and permissions → Add
user**. **Restricted** is enough for Performance / search-analytics reads;
**Full** is required for `index_inspect` (the URL Inspection API).

### 3. Build
```
npm ci
npm run build
```

### 4. Wire into Claude Code
Register at **user** scope. On Windows/PowerShell the
`claude mcp add … -e KEY=VAL -- node …` form fails to parse
(`error: missing required argument 'commandOrUrl'`); pass the whole config as a
single-quoted JSON blob with **forward-slash** paths (no backslash escaping):
```
claude mcp add-json gsc-mcp -s user '{"type":"stdio","command":"node","args":["<ABS_PATH>/planomato-gsc-mcp-server/dist/index.js"],"env":{"GOOGLE_APPLICATION_CREDENTIALS":"<ABS_PATH>/service-account.json"}}'
```
Confirm with `claude mcp list` (should show `gsc-mcp`), then **restart Claude
Code** — MCP tools load at session start. Tools appear as `mcp__gsc-mcp__*`.

### 5. Verify
Call the `list_sites` tool; it should list your property. Then `search_analytics`
for a date range.

## Credentials & security
- The service-account **private key** stays OUTSIDE this repo and is passed only
  via the `GOOGLE_APPLICATION_CREDENTIALS` env var in the MCP registration. Never
  commit it; `.gitignore` blocks `*-sa.json`, `service-account*.json`,
  `tokens.json`, `client_secret*.json`, and `NOTES.local.md`.
- Access is read-only twice over (readonly scope + pruned write tool). To revoke
  access, remove the service-account user from the Search Console property, or
  rotate/delete the key in GCP IAM.
- Machine-specific values for a given install (exact paths, the registration
  command used, key rotation) belong in a git-ignored `NOTES.local.md` next to
  this file — never in this committed guide.

## Rebuilding after changes
Claude Code runs the compiled `dist/`, so after editing `src/`:
```
npm run build
```
(then restart Claude Code if the tool surface changed).

## Updating from upstream
```
git fetch upstream
git log --oneline upstream/master   # review what changed
git rebase upstream/master          # replay our patches on top
npm ci && npm run build
```
Review the upstream diff before rebuilding — this runs with access to a Google
service-account key.

## Tools exposed (all read-only)
`list_sites`, `search_analytics`, `enhanced_search_analytics`,
`detect_quick_wins`, `index_inspect`, `list_sitemaps`, `get_sitemap`.
