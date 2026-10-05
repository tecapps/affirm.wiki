# CI

GitHub Actions runs checks on every push and pull request. It doesn't deploy; [Workers Builds](Deployment) does that.

## CI workflow

`.github/workflows/ci.yaml` runs one job, `lint`, on Ubuntu:

1. **Checkout**, then **pnpm and Node**, installed with `pnpm/setup` and a dependency cache.
2. **Worker types are current.** Runs `git diff --exit-code -- worker-configuration.d.ts`. The install step regenerates
   the file, so this fails if the committed copy is stale.
3. **Trunk**, through `trunk-io/trunk-action`, which runs every linter on [Linting and formatting](Linting-and-Formatting).
4. **Typecheck** with `pnpm run lint:types`.
5. **Build** with `pnpm run build`.

The workflow has read-only permissions, and every action is pinned to a commit SHA.

It doesn't run Vitest or Playwright. Run `pnpm run test:e2e` yourself. See [Testing](Testing).

### When the Worker types check fails

Regenerate and commit the file:

```bash
pnpm run types
git add worker-configuration.d.ts
```

A different Wrangler version can produce different output, so run `pnpm install` first to get the locked version.

## DevSkim workflow

`.github/workflows/devskim.yaml` runs [Microsoft DevSkim](https://github.com/microsoft/DevSkim), a security linter, on
every push and pull request. It uploads the results as SARIF to GitHub code scanning, where they appear under the
repository's **Security** tab. It skips `.git`, `bin`, `pnpm-lock.yaml`, and `worker-configuration.d.ts`.

## Dependabot

`.github/dependabot.yml` checks daily for npm and GitHub Actions updates. Each ecosystem gets one grouped pull request
against `staging`, with up to 100 open at a time.

## Code owners

`.github/CODEOWNERS` assigns every file to `@synmux`, so that account is requested as a reviewer on every pull request.
