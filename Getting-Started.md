# Getting started

This page takes you from nothing to a running dev server. It takes about 15 minutes if your tools are already in place.

## Prerequisites

- **Git, set up to sign commits.** An SSH key works, so you don't need GnuPG. See [Commit signing](Commit-Signing).
- **[mise](https://mise.jdx.dev)**, which installs pnpm, Node.js, and Rust at the versions the repository pins.
- **Push access to [tecapps/affirm](https://github.com/tecapps/affirm).** If you can see the repository but can't push,
  contact syn.

You don't need a global Trunk install, because Trunk comes in as a dev dependency. See [Tooling](Tooling#trunk).

```mermaid
flowchart TD
    A["Clone the repository"] --> B["mise trust + mise install"]
    B --> C["pnpm install"]
    C --> D["Create .env from .env.example"]
    D --> E["pnpm run db:migrate"]
    E --> F["pnpm run dev"]
```

## 1. Clone the repository

```bash
git clone git@github.com:tecapps/affirm.git
cd affirm
```

The default branch on GitHub is `production`, but you never work on it directly. Feature work starts from `staging`; see
[Branching and pull requests](Branching-and-Pull-Requests).

## 2. Install the toolchain

```bash
mise trust     # trust the repository's mise.toml
mise install   # install pnpm, Node.js, and Rust
```

`mise.toml` is the source of truth for tool versions. [Tooling](Tooling) explains what it pins and why the other version
files exist.

## 3. Install dependencies

```bash
pnpm install
```

The `postinstall` script then runs `nuxt prepare` and `wrangler types`. Run `git status` afterwards: if
`worker-configuration.d.ts` changed, your Wrangler version differs from the one that generated the committed file, and
CI fails on that difference. See [CI](CI#ci-workflow).

## 4. Create your `.env`

```bash
cp .env.example .env
```

Fill in the values from [tecapps/secrets](https://github.com/tecapps/secrets). [Environment variables](Environment-Variables)
explains each variable and which ones you need for which task.

> [!WARNING]
> `.dev.vars` is a committed symlink to `.env`. Leave it alone. If you replace it with a real file, Git sees a change to
> a tracked file, and your secrets can end up in a commit.

## 5. Set up the local database

```bash
pnpm run db:migrate
```

This applies the migrations to a local D1 database. Run it again whenever you pull changes that add migrations.

## 6. Start the dev server

```bash
pnpm run dev
```

The app serves at `http://localhost:3000`, reloads as you save, and talks to the local D1 database that
`wrangler.dev.jsonc` configures. `mise run start` does the same thing.

## Next steps

- Set up your editor: [VS Code](Editor-Setup-VS-Code) or [WebStorm](Editor-Setup-WebStorm).
- Learn the layout: [Project structure](Project-Structure).
- Read [Gotchas](Gotchas) before you change a build or deploy script.

## Setup checklist

- [ ] Set up SSH commit signing
- [ ] Install mise
- [ ] Clone the repository and `cd affirm`
- [ ] Run `mise trust && mise install`
- [ ] Run `pnpm install`, then check `git status`
- [ ] Copy `.env.example` to `.env` and fill in the values from `tecapps/secrets`
- [ ] Run `pnpm run db:migrate`
- [ ] Run `pnpm run dev` and open `http://localhost:3000`
- [ ] Set up your editor
- [ ] Create a test branch called `yourname/test-setup`
- [ ] Run `pnpm run lint:fix` to check that linting works
