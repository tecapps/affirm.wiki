# Configuration files

Affirm keeps one Wrangler config per environment, and `nuxt.config.ts` repeats the D1 bindings for the build. This page
explains how the pieces fit together.

## Wrangler configs

| File                     | Worker           | D1 database      | Used by                                      |
| ------------------------ | ---------------- | ---------------- | -------------------------------------------- |
| `wrangler.jsonc`         | `affirm`         | `affirm`         | Production deploys and migrations            |
| `wrangler.staging.jsonc` | `affirm-staging` | `affirm-staging` | Staging deploys, previews, and migrations    |
| `wrangler.dev.jsonc`     | (local)          | `affirm-local`   | `pnpm run dev` and local migrations          |

Scripts pick a config with `-c <file>`. All three share the account, the compatibility date `2026-02-01`, the
`nodejs_compat` and `no_nodejs_compat_v2` flags, and the `ASSETS`, `IMAGES`, `CF_VERSION_METADATA`, and `DB` bindings.

### Where they differ

| Setting                  | Production | Staging            | Dev      |
| ------------------------ | ---------- | ------------------ | -------- |
| `minify`                 | `true`     | `false`            | `false`  |
| `workers_dev`            | `true`     | `true`             | `false`  |
| `preview_urls`           | `true`     | `true`             | not set  |
| `observability` (logs)   | on, 100%   | on, 100%           | not set  |
| `placement`              | smart      | smart              | not set  |
| `upload_source_maps`     | `true`     | `true`             | not set  |
| `secrets.required`       | `NUXT_SESSION_PASSWORD` | not yet (see [Environment variables](Environment-Variables#staging-is-the-exception)) | `NUXT_SESSION_PASSWORD` |

Staging keeps code unminified so stack traces stay readable.

## D1 bindings

The D1 bindings appear in two places, and they must match:

1. The `d1_databases` block in each Wrangler config, which Wrangler uses for migrations and `wrangler deploy`.
2. The `$env` overrides in `nuxt.config.ts`, which Nitro uses at build time.

Nitro's `deployConfig: true` setting makes it generate its own Wrangler config during the build. The base Nuxt config
sets `d1_databases: []`, and the `production` and `staging` `$env` blocks each add exactly one database. The build
scripts pick the block:

| Script                   | Flag                    | Binding in the build      |
| ------------------------ | ----------------------- | ------------------------- |
| `pnpm run build`         | `--envName=production`  | `affirm`                  |
| `pnpm run build:staging` | `--envName=staging`     | `affirm-staging`          |
| `pnpm run dev`           | (none)                  | `affirm-local`, from `wrangler.dev.jsonc` |

> [!WARNING]
> A bare `nuxt build` has no `--envName`, so it produces a Worker with no D1 binding at all. Always build through the
> `build` or `build:staging` scripts.

If you change a database ID or add a binding, update the Wrangler config and `nuxt.config.ts` together.

## `nuxt.config.ts`

Beyond the `$env` overrides, the Nuxt config:

- Sets the Nitro preset to `cloudflare_module`, with Node compatibility on, and points the dev server at
  `wrangler.dev.jsonc`.
- Loads the Tailwind Vite plugin and the `~/assets/css/tailwind.css` entry point.
- Enables the Nuxt modules listed on [Frontend](Frontend#nuxt-modules).
- Adds `playwright.config.ts` and `tests/**/*.ts` to the Node-side TypeScript project, so `pnpm run lint:types` checks
  them.

## `drizzle.config.ts`

Points Drizzle Kit at `server/database/schema.ts`, writes migrations to `server/database/migrations/`, and connects to
remote databases with the `d1-http` driver. See [Remote database access](Remote-Database-Access).

## Worker types

`worker-configuration.d.ts` holds the `Env` interface and the Workers runtime types. `pnpm run types` regenerates it
with `wrangler types`, and `pnpm install` runs that step too.

- Wrangler builds `Env` from the bindings and the `secrets.required` list, not from your `.env`, so every machine
  produces the same file.
- The file is committed, and CI fails if it changes when regenerated. After you add a binding or secret, or bump
  Wrangler, run `pnpm run types` and commit the result.
- `shared/cloudflare.d.ts` uses `Env` to type `event.context.cloudflare` in server routes.
- Linters and Prettier skip the file.

## Other config files

| File                    | Purpose                                                        |
| ----------------------- | -------------------------------------------------------------- |
| `vitest.config.ts`      | Unit test configuration. See [Testing](Testing)                |
| `playwright.config.ts`  | End-to-end test configuration. See [Testing](Testing)          |
| `eslint.config.mjs`     | ESLint flat config. See [Linting and formatting](Linting-and-Formatting) |
| `.trunk/trunk.yaml`     | Trunk linters and Git hooks                                    |
| `.editorconfig`         | Two-space indent, LF line endings, 120-character lines         |
| `.fastconventional.yaml` | Commit message rules. See [Commit conventions](Commit-Conventions) |
| `tsconfig.json`         | References the TypeScript projects that Nuxt generates in `.nuxt/` |
| `mise.toml`             | Tool versions and tasks. See [Tooling](Tooling)                |
| `pnpm-workspace.yaml`   | pnpm install policy. See [Tooling](Tooling#pnpm-workspaceyaml) |
