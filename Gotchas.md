# Gotchas

## Builds and deploys

- **Every build needs `--envName`.** A bare `nuxt build` produces a Worker with no D1 binding. Use `pnpm run build` or
  `pnpm run build:staging`, which pass it for you. See [Configuration files](Configuration-Files#d1-bindings).
- **D1 bindings live in two places.** The Wrangler configs and the `$env` block in `nuxt.config.ts` both define them,
  because Nitro generates its own Wrangler config at build time. Change them together.
- **Manual deploys skip migrations.** Run `db:migrate:prod` or `db:migrate:staging` before `deploy` or `deploy:staging`.
  See [Manual deployment](Manual-Deployment).
- **GitHub Actions doesn't deploy.** Workers Builds does. `ci.yaml` only lints, type-checks, and builds.
- **Workers Builds commands live in the Cloudflare dashboard.** Renaming a `package.json` script they call breaks
  deploys silently until someone updates the trigger.

## Database

- **There's no `--database-id` flag** on `wrangler d1 migrations apply`. Wrangler reads the database from the
  `d1_databases` binding in the config you pass with `-c`.
- **Never edit migration SQL by hand.** Change the schema and run `pnpm run db:generate`.
- **Previews don't run migrations.** A branch that adds a migration runs against the old staging schema until it merges.
- **Your local database doesn't update itself.** Run `pnpm run db:migrate` after pulling changes that add migrations.
- **Every Drizzle field needs its own column name.** Two fields pointing at one name produce one column. That has
  already happened once; see [Known issues](Known-Issues).

## Environment and secrets

- **Leave the `.dev.vars` symlink alone.** It points at `.env`. A real file in its place is a tracked change that can
  leak your secrets into a commit.
- **Declare every Worker secret in `secrets.required`** in `wrangler.jsonc` and `wrangler.dev.jsonc`. `wrangler types`
  builds `Env` from that list, and `wrangler deploy` refuses to run without the listed secrets.
- **Commit `worker-configuration.d.ts` when it changes.** CI fails on a stale copy.
- **Without mise, nothing loads `.env` into your shell**, so Drizzle Studio and `db:push` can't find their credentials.
  Export them yourself.

## Nuxt

- **Nuxt 3 and Nuxt 4 docs differ**, especially around the `app/` directory. Check which version a page covers, and
  start from the [Nuxt 4 docs](https://nuxt.com/docs/4.x).
- **`~` means `app/`, not the repository root.** Use `~~` for the root. `AGENTS.md` gets this wrong.
- **Don't import auto-imported things.** That covers Vue APIs, Nuxt composables, and anything in `components/`,
  `composables/`, `server/utils/`, or `shared/utils/`.
- **Use `pnpm run dev`, not a bare Vite server.** Only Nitro's Cloudflare dev preset provides the `DB`, `ASSETS`, and other
  bindings.

## Tooling

- **New package versions won't install for a week.** `minimumReleaseAge` in `pnpm-workspace.yaml` blocks anything newer.
  See [Tooling](Tooling#pnpm-workspaceyaml).
- **Use pnpm only.** mise disables npm, yarn, and bun in this repository.
- **`mise.toml` is the source of truth for versions.** `.node-version` and `.tool-versions` exist for Workers Builds.
- **Playwright reuses whatever is on port 3010** outside CI, even a server from another worktree.
- **`pnpm run format` doesn't stage anything.** Review the changes, then stage them yourself.

## Process

- **Branch from `staging`, not `production`**, even though `production` is the GitHub default.
- **Don't use `wt merge`.** Protected branches only accept pull requests. See [Worktrunk](Worktrunk).
- **Every commit needs a scope**, such as `feat(frontend): …`. See [Commit conventions](Commit-Conventions).
