# Commands

Every script runs through pnpm: `pnpm run <script>`. To run a binary from `node_modules/.bin` instead, use
`pnpm exec <binary>`.

## Everyday

| Command              | What it does                                                   |
| -------------------- | -------------------------------------------------------------- |
| `pnpm install`       | Installs dependencies, then runs `nuxt prepare` and `wrangler types` |
| `pnpm run dev`       | Starts the dev server on `http://localhost:3000` with a local D1 database |
| `pnpm run lint:fix`  | Runs ESLint and Trunk, applying fixes                          |
| `pnpm run format`    | Runs Prettier and Trunk's formatters; review and stage the changes yourself |
| `pnpm run lint:types` | Type-checks `.ts` and `.vue` files with `nuxt typecheck`      |
| `pnpm run test:e2e`  | Runs the Playwright suite                                      |
| `mise run start`     | Same as `pnpm run dev`                                         |
| `mise run pr`        | Opens a draft pull request against `staging`                   |

## Build and preview

| Command                  | What it does                                               |
| ------------------------ | ---------------------------------------------------------- |
| `pnpm run build`         | Production build (`--envName=production`)                  |
| `pnpm run build:staging` | Staging build (`--envName=staging`)                        |
| `pnpm run preview`       | Production build, then serves it locally with `wrangler dev` |
| `pnpm run generate`      | Static site generation with `nuxt generate`; the app doesn't use it |

## Database

| Command                       | What it does                                  |
| ----------------------------- | --------------------------------------------- |
| `pnpm run db:generate`        | Generates a migration from the schema         |
| `pnpm run db:migrate`         | Applies migrations to the local database      |
| `pnpm run db:migrate:staging` | Applies migrations to `affirm-staging`        |
| `pnpm run db:migrate:prod`    | Applies migrations to `affirm`                |
| `pnpm run db:studio:staging`  | Opens Drizzle Studio on staging               |
| `pnpm run db:studio:prod`     | Opens Drizzle Studio on production            |
| `pnpm run db:push:staging`    | Pushes the schema to staging without a migration |
| `pnpm run db:push:prod`       | Pushes the schema to production without a migration |

See [Database migrations](Database-Migrations) and [Remote database access](Remote-Database-Access).

## Testing

| Command                  | What it does                                      |
| ------------------------ | ------------------------------------------------- |
| `pnpm run test`          | Runs Vitest (no test files exist yet)             |
| `pnpm run test:watch`    | Runs Vitest in watch mode                         |
| `pnpm run test:coverage` | Runs Vitest with coverage                         |
| `pnpm run test:e2e`      | Runs Playwright                                   |
| `pnpm run test:e2e:ui`   | Runs Playwright in its interactive UI             |

See [Testing](Testing).

## Linting and formatting

| Command                    | What it does                          |
| -------------------------- | ------------------------------------- |
| `pnpm run lint`            | ESLint, Trunk, and the type check, with no fixes |
| `pnpm run lint:eslint`     | ESLint only                           |
| `pnpm run lint:eslint:fix` | ESLint with fixes                     |
| `pnpm run lint:trunk`      | Trunk only                            |
| `pnpm run lint:trunk:fix`  | Trunk with fixes                      |
| `pnpm run format:prettier` | Prettier only                         |
| `pnpm run format:trunk`    | Trunk's formatters only               |

## Deployment

Workers Builds deploys on push, so you rarely need these. See [Deployment](Deployment).

| Command                     | What it does                                                    |
| --------------------------- | --------------------------------------------------------------- |
| `pnpm run deploy`           | Production build, then `wrangler deploy -c wrangler.jsonc`      |
| `pnpm run deploy:staging`   | Staging build, then `wrangler deploy -c wrangler.staging.jsonc` |
| `pnpm run deploy:snapshot`  | Staging build, then uploads a version without deploying it      |

> [!WARNING]
> None of the deploy scripts apply migrations. See [Manual deployment](Manual-Deployment).

## Maintenance

| Command                              | What it does                                    |
| ------------------------------------ | ----------------------------------------------- |
| `pnpm run types`                     | Regenerates `worker-configuration.d.ts`         |
| `pnpm run postinstall:trunk:install` | Installs Trunk's tools non-interactively        |
| `pnpm run postinstall:trunk:upgrade` | Upgrades Trunk and its linters                  |
| `pnpm exec playwright install chromium` | Installs the browser Playwright needs        |
