# Known issues

These are problems found while building this wiki, checked against the `staging` branch at commit `45a78c3`. Remove an
entry once it's fixed.

## Code

### Two schema fields share one column

In `server/database/schema.ts`, `businessRepresentative` (a boolean) and `business` (a foreign key to `businesses.id`)
both use the SQL column name `businessRepresentative`:

```ts
businessRepresentative: integer("businessRepresentative", { mode: "boolean" }).default(false),
business: integer("businessRepresentative")
  .default(0)
  .references(() => businesses.id),
```

The migration `0000_whole_the_fury` therefore creates a single `businessRepresentative` column with a foreign key.
Writing either field overwrites the other. **Fix:** give the foreign key its own column, such as `business_id`, and
generate a new migration.

### Registration never succeeds

The `users` table requires a unique, non-null `username`, but `server/api/register.post.ts` doesn't set one, and the
register form doesn't collect one. Every insert fails, and the handler logs the attempt but reports nothing back. **Fix:**
add a username field to the form and the handler, or derive one.

### Login doesn't create a session

`server/api/login.post.ts` verifies the password and returns a message, but never calls `setUserSession`.
`nuxt-auth-utils` is installed and configured for exactly this. See [Authentication](Authentication#whats-missing).

### No input validation on auth routes

Both auth handlers use `readBody` without validating it. A missing `email` or `password` reaches Drizzle or Argon2 as
`undefined`. They also always answer with HTTP 200, even on failure.

### Copy-paste leftovers

- `server/api/register.post.ts` has a header comment that says `POST /api/login`.
- Both auth handlers carry a commented-out example from a different Argon2 library.
- `app/pages/list.vue` has the home page's header comment, and imports `PlaceLink` by hand instead of using the
  auto-imported `<PlacesPlaceLink>`.
- `scripts/test.ts` prints `hello world`.

### Placeholder data

`useFakePlaceDataDeletMe()` and the hard-coded reviews in `pages/place/[id].vue` stand in for real data. Replace them
once the places tables exist.

## Configuration

### Staging doesn't declare its required secret

`wrangler.staging.jsonc` has a TODO to add `secrets.required` once `NUXT_SESSION_PASSWORD` is set on `affirm-staging`.
Until then, staging deploys don't check for the secret. See
[Environment variables](Environment-Variables#staging-is-the-exception).

### Tests don't run in CI

`ci.yaml` runs neither Vitest nor Playwright, so the end-to-end suite only runs when someone remembers to.

## Documentation drift in the repository

- **Nuxt Content.** `README.md` and `GETTING-STARTED.md` say Nuxt Content is installed but not enabled. It isn't in
  `package.json` at all.
- **The `~` alias.** `AGENTS.md` says `~` is the project root (`~/server/utils/db`). In Nuxt 4, `~` is `app/`, and the
  code uses `~~` and `#server` for the root and the server directory.
- **Nuxt modules.** `README.md` lists the ESLint, Fonts, Icon, Image, and Scripts modules, but `nuxt-auth-utils` is
  enabled too.
- **`CLAUDE.md`** is a copy of `AGENTS.md` rather than a symlink to it, so the two can drift.
