# Environment variables

Affirm reads configuration from two places: a local `.env` file for your tooling and the dev server, and Worker secrets
for the deployed Workers.

## The `.env` file

Copy `.env.example` to `.env` and fill it in from [tecapps/secrets](https://github.com/tecapps/secrets). Git ignores
`.env`.

| Variable                            | Used by                                       | What it holds                                   |
| ----------------------------------- | --------------------------------------------- | ----------------------------------------------- |
| `CLOUDFLARE_ACCOUNT_ID`             | Drizzle Kit (`db:studio:*`, `db:push:*`)      | The Cloudflare account that owns the databases  |
| `CLOUDFLARE_D1_TOKEN`               | Drizzle Kit                                   | An API token with D1 access                     |
| `CLOUDFLARE_PRODUCTION_DATABASE_ID` | `db:studio:prod`, `db:push:prod`              | The ID of the `affirm` D1 database              |
| `CLOUDFLARE_STAGING_DATABASE_ID`    | `db:studio:staging`, `db:push:staging`        | The ID of the `affirm-staging` D1 database      |
| `CLOUDFLARE_DATABASE_ID`            | Drizzle Kit, through `drizzle.config.ts`      | Set by the scripts from one of the two IDs above |
| `NUXT_SESSION_PASSWORD`             | `nuxt-auth-utils`, in dev and on every Worker | The key that seals session cookies, at least 32 characters |

You don't fill in `CLOUDFLARE_DATABASE_ID` by hand. The `db:studio:*` and `db:push:*` scripts copy the production or
staging ID into it before they run Drizzle Kit. See [Remote database access](Remote-Database-Access).

### What you need for each task

- **Running the dev server:** `NUXT_SESSION_PASSWORD`. If it's missing, `nuxt-auth-utils` generates one the first time
  you run Nuxt in development and writes it to `.env`. Use the value from `tecapps/secrets` instead.
- **Local migrations and tests:** nothing beyond the dev server's needs, because they use the local D1 database.
- **Drizzle Studio or `db:push`:** the account ID, the D1 token, and the database ID for the environment you're touching.

If you're unsure which values you need, ask syn.

## How the values reach each tool

- **mise** loads `.env` into your shell environment, because `mise.toml` sets `env_file = ".env"`. That's how Drizzle
  Kit sees the Cloudflare variables. Without mise, export them yourself.
- **Wrangler and the dev server** read `.dev.vars`, which is a committed symlink to `.env`. `.dev.vars.example` is a
  matching symlink to `.env.example`.
- mise also sets `AFFIRM_MISE_ACTIVE=true`, which tells you mise is active in the current shell.

> [!WARNING]
> Leave the `.dev.vars` symlink alone. If you replace it with a real file, Git sees a change to a tracked file, and your
> secrets can end up in a commit.

## Worker secrets

Deployed Workers don't read `.env`. Their runtime secrets live on the Worker itself, set with `wrangler secret put`.

Declare every Worker secret in `secrets.required` in both `wrangler.jsonc` and `wrangler.dev.jsonc`. Today that list
holds only `NUXT_SESSION_PASSWORD`. Declaring secrets there has two effects:

1. `wrangler types` builds the `Env` type in `worker-configuration.d.ts` from that list, not from your local `.env`, so
   the generated file comes out the same on every machine.
2. `wrangler deploy` refuses to deploy if a listed secret isn't set on the Worker.

### Staging is the exception

`wrangler.staging.jsonc` doesn't declare `secrets.required` yet. A comment in the file explains why: the secret isn't set
on `affirm-staging`, and declaring it first would make every staging deploy and preview upload fail. The fix is:

```bash
pnpm exec wrangler secret put NUXT_SESSION_PASSWORD -c wrangler.staging.jsonc
```

Then add `"secrets": { "required": ["NUXT_SESSION_PASSWORD"] }` to `wrangler.staging.jsonc`. [Known issues](Known-Issues) tracks the fix.

## Adding a new secret

1. Add it to `.env.example` with an empty value, and to `tecapps/secrets`.
2. Add it to `secrets.required` in `wrangler.jsonc` and `wrangler.dev.jsonc`.
3. Set it on each Worker with `pnpm exec wrangler secret put NAME -c <config>`.
4. Run `pnpm run types` and commit the updated `worker-configuration.d.ts`.
