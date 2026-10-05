# Database migrations

Drizzle Kit generates SQL migrations from the schema, and Wrangler applies them to D1.

## Changing the schema

```mermaid
flowchart TD
    S1["Edit server/database/schema.ts"] --> S2["pnpm run db:generate"]
    S2 --> S3["pnpm run db:migrate"]
    S3 --> LOCAL["affirm-local"]
    S3 --> S4["Commit the migration files"]
    S4 --> S5["Push / merge to staging or production"]
    S5 --> WB["Workers Builds applies the migrations, then deploys"]
```

1. Edit `server/database/schema.ts`.
2. Run `pnpm run db:generate`. Drizzle Kit writes a new SQL file and a snapshot to `server/database/migrations/`.
3. Run `pnpm run db:migrate` to apply it to your local database.
4. Commit the migration files with the schema change.

When the change reaches `staging` or `production`, Workers Builds applies the migrations to that environment's database
before it deploys the new code. You don't run anything by hand.

## Migration scripts

| Script                       | Target           | Config file              |
| ---------------------------- | ---------------- | ------------------------ |
| `pnpm run db:generate`       | (generates files) | `drizzle.config.ts`     |
| `pnpm run db:migrate`        | `affirm-local`   | `wrangler.dev.jsonc`     |
| `pnpm run db:migrate:staging` | `affirm-staging` | `wrangler.staging.jsonc` |
| `pnpm run db:migrate:prod`   | `affirm`         | `wrangler.jsonc`         |

Each `db:migrate*` script runs `wrangler d1 migrations apply DB` with `-c <config>`, and Wrangler finds the database
through the `DB` binding in that file.

## Rules

- **Never edit the generated SQL.** If a migration is wrong, change the schema and generate another.
- **Never pass `--database-id` to Wrangler.** `d1 migrations apply` has no such flag. It reads the database from the
  config file named with `-c`.
- **Migrate before a manual deploy.** The `deploy` scripts don't run migrations. See [Manual deployment](Manual-Deployment).
- **Previews don't migrate.** A push to a feature branch uploads a preview that runs against the current staging schema.
  If your branch adds a migration, the preview runs new code against the old schema until the branch merges.
- **Re-run `db:migrate` after pulling.** Someone else's migration doesn't reach your local database until you apply it.

## Existing migrations

| Migration              | What it does                                                   |
| ---------------------- | -------------------------------------------------------------- |
| `0000_whole_the_fury`  | Creates `businesses` and `users`, plus unique indexes on email and username |

Drizzle Kit picks the random names. `meta/_journal.json` records the order.

## `db:push` versus migrations

`pnpm run db:push:staging` and `pnpm run db:push:prod` make a remote database match the schema directly, with no
migration file. That skips the history that Workers Builds relies on, so use migrations for anything you intend to
keep. [Remote database access](Remote-Database-Access) covers the credentials these scripts need.
