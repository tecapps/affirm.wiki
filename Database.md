# Database

Affirm stores its data in [Cloudflare D1](https://developers.cloudflare.com/d1/), which is built on SQLite, and talks to
it through [Drizzle ORM](https://orm.drizzle.team).

## One database per environment

| Environment | Worker           | D1 database      | Wrangler config          | Branch       |
| ----------- | ---------------- | ---------------- | ------------------------ | ------------ |
| Local dev   | (none)           | `affirm-local`   | `wrangler.dev.jsonc`     | any          |
| Staging     | `affirm-staging` | `affirm-staging` | `wrangler.staging.jsonc` | `staging`    |
| Production  | `affirm`         | `affirm`         | `wrangler.jsonc`         | `production` |

Every environment binds its database as `DB`, and all three share the migrations in `server/database/migrations/`.

The local database lives on disk under `.wrangler/`. Pull requests and branch previews run against the staging database,
so treat staging data as shared and disposable.

## Schema

The schema lives in `server/database/schema.ts`, written with `drizzle-orm/sqlite-core`. `server/database/index.ts`
re-exports it.

### `users`

| Column                   | Type                 | Constraints                 | Notes                                    |
| ------------------------ | -------------------- | --------------------------- | ---------------------------------------- |
| `id`                     | integer              | primary key, autoincrement  |                                          |
| `email`                  | text                 | not null, unique            | Login identifier                         |
| `username`               | text                 | not null, unique            | Not yet collected at registration        |
| `name`                   | text                 | not null                    |                                          |
| `password`               | text                 | not null                    | Encoded Argon2id hash                    |
| `businessRepresentative` | integer              | default `0`, FK to `businesses.id` | See the following warning         |
| `verified`               | integer (boolean)    | default `false`             |                                          |
| `created_at`             | integer (timestamp)  | not null                    | Set on insert by Drizzle                 |
| `updated_at`             | integer (timestamp)  | not null                    | Set on insert and update by Drizzle      |

> [!WARNING]
> The schema defines two fields, `businessRepresentative` (a boolean) and `business` (a foreign key), that both map to
> the same SQL column, `businessRepresentative`. The generated migration therefore has one column doing two jobs. Fix
> the schema, for example, by renaming the foreign key column to `business_id`, before anything relies on either field.
> See [Known issues](Known-Issues).

### `businesses`

| Column | Type    | Constraints                |
| ------ | ------- | -------------------------- |
| `id`   | integer | primary key, autoincrement |

The table is a stub, there so `users` has something to reference.

### Planned tables

Commented-out placeholders in the schema hint at what's coming: `tags`, `locations`, `responses`, and `questions`.

## Defining a table

```ts
import { sqliteTable, text, integer } from "drizzle-orm/sqlite-core";

export const places = sqliteTable("places", {
  id: integer("id").primaryKey({ autoIncrement: true }),
  name: text("name").notNull(),
  createdAt: integer("created_at", { mode: "timestamp" })
    .notNull()
    .$defaultFn(() => new Date()),
});
```

Follow these SQLite rules when you define a table:

- SQLite has no boolean or date types. Use `integer` with `mode: "boolean"` or `mode: "timestamp"`, and Drizzle converts
  the values for you.
- The first argument to each column builder is the SQL column name. Give every field its own name.
- `$defaultFn` and `$onUpdateFn` run in JavaScript, not in the database, so rows written outside Drizzle don't get them.

After any schema change, generate a migration. See [Database migrations](Database-Migrations).

## Querying

Call `useDB(event)` in a server route. It returns a Drizzle client with the schema attached, so both the query builder
and the relational API work:

```ts
const db = useDB(event);

// Query builder
const rows = await db.select().from(users).where(eq(users.email, email));

// Relational API
const all = await db.query.users.findMany();
```

[Server API](Server-API#talking-to-the-database) shows a full handler.

## Related pages

- [Database migrations](Database-Migrations)
- [Remote database access](Remote-Database-Access)
- [Configuration files](Configuration-Files#d1-bindings)
