# Deployment Notes

Self-hosted CloudFlare-ImgBed (fork of MarSeventh/CloudFlare-ImgBed).

## Resources (cf2 / Smmoeff account `756c94546a167d6af948aee285f4212b`)

| Resource | Name | ID |
|---|---|---|
| Worker | `imgbed` | — |
| D1 Database | `img_d1` | `26f7345a-722e-486b-b613-cdbf83f2936b` |
| R2 Bucket | `imgbed` | — |
| KV Namespace | `img_url` | `9eccb229e1ef4f78b9b32d5c899fa36c` |
| Domain | `imgbed.223226.xyz` | Custom Domain (zone `223226.xyz`) |
| Secret | `AI_CONFIG_SECRET` | Worker secret |

The first account (cf1) was banned in 2026-11. The old D1 `imgbed` / KV `imgbed`
IDs documented here before (`97e2fac3…`, `7b2028bb…`) live on that dead account —
do not use them.

## Version

- Backend / frontend: CloudFlare-ImgBed **v2.7.9**
- Migration applied on the D1 database: `database/migrations/v2.7.9_add_files_expires_index.sql`
  (`idx_files_expires`, targets `json_extract(metadata,'$.ExpiresAt')`)

## Deploy

Deployed as a **Worker** (not Pages):

```bash
npm ci --workspace=@cloudflare-imgbed/common --workspace=@cloudflare-imgbed/worker --omit=dev
node deploy/worker/generate-routes.js
wrangler deploy --config deploy/worker/wrangler.toml
```

`deploy/worker/wrangler.toml` is local-only (gitignored) and holds the D1 / R2 / KV ids above.

`.github/workflows/deploy-worker.yml` has been **manual-only** since 2026-12-01
(Actions → "Deploy to Cloudflare Workers" → Run workflow). It used to run on every
push and always failed, because its secrets still point at the banned cf1 account.
To bring auto-deploy back: re-create `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`,
`D1_DATABASE_ID`, `R2_BUCKET_NAME`, `WORKER_NAME=imgbed` for cf2, then add the
`push: branches: [main]` trigger back to the workflow.

## Sync upstream

GitHub "Sync fork → **Update branch**" only appears when the fork has no commits of its own.
**Never use "Discard commits"** — it wipes local changes (e.g. this file).

Since pushes made through the GitHub MCP do not trigger `schedule`d workflows and
binary files (`frontend-dist/*.gz`, images) cannot be pushed through the contents API,
an upstream sync is done with a one-shot workflow: add a temporary workflow that
`rsync`s the upstream tag over the tree (keeping `.github/workflows` and this file),
push it to `main` to trigger it, then delete it.
