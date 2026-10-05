# Manual deployment

[Workers Builds](Deployment) deploys on push, so you rarely need to deploy by hand. This page covers the escape hatch.

> [!WARNING]
> The `deploy` and `deploy:staging` scripts only build and run `wrangler deploy`. They don't apply D1 migrations. Run
> the matching `db:migrate:*` script first, or the new code goes live against the old schema.

## Production

```bash
pnpm run db:migrate:prod
pnpm run deploy
```

`deploy` runs `pnpm run build` (with `--envName=production`), then `wrangler deploy -c wrangler.jsonc`.

## Staging

```bash
pnpm run db:migrate:staging
pnpm run deploy:staging
```

`deploy:staging` runs `pnpm run build:staging`, then `wrangler deploy -c wrangler.staging.jsonc`. It sends the new version
straight to live staging traffic, as a push to `staging` does.

## Upload without deploying

```bash
pnpm run deploy:snapshot
```

This builds with the staging configuration and runs `wrangler versions upload`, as Workers Builds does for feature
branches. The version gets a preview URL but takes no traffic. It skips migrations too.

## What you need

- A Wrangler login with access to the account: `pnpm exec wrangler login`.
- For production, `NUXT_SESSION_PASSWORD` must already be set on the Worker, or `wrangler deploy` refuses to run. See
  [Environment variables](Environment-Variables#worker-secrets).

## Don't

- Don't run a bare `nuxt build` before deploying. Without `--envName`, the build has no D1 binding.
- Don't pass `--database-id` to Wrangler. It isn't a valid flag for `d1 migrations apply`.
