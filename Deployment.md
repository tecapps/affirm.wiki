# Deployment

[Cloudflare Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/), Cloudflare's built-in CI/CD,
deploys Affirm when you push. GitHub Actions doesn't deploy anything; it runs checks only.

## What happens when you push

| You push to          | Worker           | Result                                                                 |
| -------------------- | ---------------- | ---------------------------------------------------------------------- |
| `production`         | `affirm`         | Applies migrations to the production database, then deploys to live traffic |
| `staging`            | `affirm-staging` | Applies migrations to the staging database, then deploys to live staging |
| Any other branch     | `affirm-staging` | Uploads a preview version, without deploying it or running migrations  |

```mermaid
flowchart LR
    DEV["Push"] --> CI["GitHub Actions: lint, typecheck, build"]
    DEV -->|"production"| PROD["affirm Worker"]
    DEV -->|"staging"| STG["affirm-staging Worker"]
    DEV -->|"other branches"| PREV["Preview version on affirm-staging"]
```

## Workers Builds commands

Workers Builds triggers connect both Workers to the repository. Each build installs dependencies with pnpm, then runs:

| Worker           | Branches              | Build command            | Deploy command                                                     |
| ---------------- | --------------------- | ------------------------ | ------------------------------------------------------------------ |
| `affirm`         | `production`          | `pnpm run build`         | `pnpm run db:migrate:prod && pnpm run deploy:wrangler`             |
| `affirm-staging` | `staging`             | `pnpm run build:staging` | `pnpm run db:migrate:staging && pnpm run deploy:staging:wrangler`  |
| `affirm-staging` | every other branch    | `pnpm run build:staging` | `pnpm run deploy:snapshot:wrangler`                                |

These commands live in the Cloudflare dashboard, not in the repository. If you rename a script they call, update the
triggers too.

Migrations run before the deploy, so new code never meets an old schema on `staging` or `production`.

## Previews

Every push to a feature branch builds with the staging configuration and uploads a new version of `affirm-staging`
with `wrangler versions upload`. The version gets its own preview URL, and the pull request shows the build as a check.

Previews use the staging database without your branch's migrations, so they run against the existing staging schema.

## Where the app is served

The Workers have no custom domain or routes. They serve only on `workers.dev` subdomains, with preview URLs turned on.

Adding a domain is a small change to `wrangler.jsonc`. When you add one, route both the bare `domain.tld` and
`www.domain.tld`.

## Observability

Production and staging have Workers observability on, with every invocation logged (`head_sampling_rate: 1`), and both
upload source maps. Look at logs in the Cloudflare dashboard under **Workers & Pages** > the Worker > **Observability**.
`logpush` is off.

Smart placement is on for both, so Cloudflare can run the Worker close to the services it calls, such as D1, instead of
close to the visitor.

## Building locally

```bash
pnpm run build     # production build, into .output/
pnpm run preview   # production build, served with wrangler dev
```

## Related pages

- [Manual deployment](Manual-Deployment), the escape hatch.
- [CI](CI), the checks GitHub Actions runs.
- [Configuration files](Configuration-Files) for the per-environment Wrangler configs.
