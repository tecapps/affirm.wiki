# Glossary

**Binding.** A named handle that Cloudflare gives a Worker at runtime, such as `DB` for the D1 database or `ASSETS` for
static files. Wrangler configs declare bindings, and server code reads them from `event.context.cloudflare.env`.

**Cloudflare Workers.** Cloudflare's serverless platform, which runs JavaScript at the edge. Affirm runs as two
Workers: `affirm` and `affirm-staging`.

**D1.** Cloudflare's serverless SQL database, built on SQLite. Affirm has one D1 database per environment.

**Drizzle ORM.** The TypeScript library Affirm uses to define tables and query D1. **Drizzle Kit** is its command-line
companion, which generates migrations and runs Drizzle Studio.

**Drizzle Studio.** A browser-based viewer and editor for database tables. See
[Remote database access](Remote-Database-Access).

**`$env` override.** A block in `nuxt.config.ts` that applies only when the build runs with a matching `--envName`.
Affirm uses them to give each build exactly one D1 binding.

**mise.** The tool that installs and pins pnpm, Node.js, and Rust, and loads `.env`. See [Tooling](Tooling).

**Nitro.** The server engine inside Nuxt. It runs the API routes and builds the Worker.

**Preview version.** A Worker version uploaded without taking traffic, reachable at its own preview URL. Workers Builds
creates one for every push to a feature branch.

**Trunk.** A tool that installs and runs many linters and formatters from one config. See
[Linting and formatting](Linting-and-Formatting).

**Workers Builds.** Cloudflare's built-in CI/CD, which builds and deploys Affirm on push. See [Deployment](Deployment).

**Worktree.** An extra checkout of the same Git repository in another directory, on another branch. See
[Worktrunk](Worktrunk).

**Wrangler.** Cloudflare's command-line tool for Workers. Affirm uses it for local development, D1 migrations, deploys,
and generating types.
