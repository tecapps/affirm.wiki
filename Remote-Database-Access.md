# Remote database access

Drizzle Kit can reach the staging and production D1 databases over Cloudflare's HTTP API. You use this for
[Drizzle Studio](https://orm.drizzle.team/drizzle-studio/overview), a browser-based table viewer and editor, and for
`db:push`.

## Scripts

| Script                     | What it does                                     |
| -------------------------- | ------------------------------------------------ |
| `pnpm run db:studio:staging` | Opens Drizzle Studio on `affirm-staging`       |
| `pnpm run db:studio:prod`  | Opens Drizzle Studio on `affirm`                 |
| `pnpm run db:push:staging` | Pushes the schema straight to `affirm-staging`   |
| `pnpm run db:push:prod`    | Pushes the schema straight to `affirm`           |

> [!CAUTION]
> These scripts touch live data. Studio edits rows directly, and `db:push` changes tables without a migration. Prefer
> [migrations](Database-Migrations) for schema changes, and be careful in production.

## Credentials

The scripts need these variables in your environment:

- `CLOUDFLARE_ACCOUNT_ID`
- `CLOUDFLARE_D1_TOKEN`
- `CLOUDFLARE_STAGING_DATABASE_ID` or `CLOUDFLARE_PRODUCTION_DATABASE_ID`

mise loads them from `.env`. Without mise, export them yourself. [Environment variables](Environment-Variables) says
where to get the values.

## How it works

`drizzle.config.ts` uses the `d1-http` driver and reads three variables:

```ts
dbCredentials: {
  accountId: process.env.CLOUDFLARE_ACCOUNT_ID!,
  databaseId: process.env.CLOUDFLARE_DATABASE_ID!,
  token: process.env.CLOUDFLARE_D1_TOKEN!,
},
```

Each script sets `CLOUDFLARE_DATABASE_ID` from the matching environment-specific ID before it starts Drizzle Kit:

```bash
CLOUDFLARE_DATABASE_ID=$CLOUDFLARE_STAGING_DATABASE_ID pnpm exec drizzle-kit studio
```

That `VAR=value command` syntax is POSIX shell, which pnpm uses to run scripts, so it works even if your interactive
shell is fish.

## Looking at the local database

The local database is a SQLite file under `.wrangler/state/`. To run SQL against it, use Wrangler:

```bash
pnpm exec wrangler d1 execute DB --local -c wrangler.dev.jsonc --command "SELECT * FROM users"
```
