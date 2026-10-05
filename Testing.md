# Testing

Affirm has two test runners: Vitest for unit tests, and Playwright for end-to-end tests. Only Playwright has tests so far.

## Vitest

`vitest.config.ts` holds a single configuration with no named projects. It excludes build output, tool directories,
and `tests/e2e/`, so Vitest never picks up the Playwright specs.

No Vitest test files are checked in. To check that discovery works without failing on the empty suite, run:

```bash
pnpm run test --run --passWithNoTests
```

When you add unit tests, put them next to the code as `*.test.ts` or `*.spec.ts`, outside `tests/e2e/`.

## Playwright

The end-to-end specs live in `tests/e2e/`, and `playwright.config.ts` configures them.

### First run

Install the browser once:

```bash
pnpm exec playwright install chromium
```

Then run the suite:

```bash
pnpm run test:e2e      # headless
pnpm run test:e2e:ui   # interactive UI
```

You don't need `pnpm run dev` running. Playwright starts its own server.

### What the config does

- **Starts a server.** It runs `pnpm run db:migrate && pnpm exec nuxt dev --port 3010`, so the local database has the
  latest schema even on a fresh clone. The dev server emulates the Worker bindings, including D1.
- **Uses port 3010.** A dedicated port stops the suite from reusing a dev server that another checkout or worktree has on
  port 3000.
- **Waits for readiness** by polling `http://localhost:3010/api/ping`, for up to three minutes.
- **Reuses an existing server** on port 3010 locally, but never in CI.
- **Runs Chromium only**, as Desktop Chrome.
- **In CI** (`CI` set), it retries failures twice, fails on a stray `test.only`, reports in GitHub format, and records a
  trace on the first retry.

### Current tests

`tests/e2e/smoke.spec.ts` covers:

| Test                                               | Checks                                                             |
| -------------------------------------------------- | ------------------------------------------------------------------ |
| Home page renders the hero                         | The `Welcome to Affirm` heading and the `pong` text from the server |
| Login form labels                                  | Each label targets its own input, with the right `type`            |
| `GET /api/ping`                                    | Returns `{ error: false, message: "pong" }`                        |
| `POST /api/login` rejects an unknown user          | The D1 binding works; a broken binding would surface as a 500      |

### Type checking

`nuxt.config.ts` adds `playwright.config.ts` and `tests/**/*.ts` to the Node-side TypeScript project, so
`pnpm run lint:types` type-checks the tests too.

## In CI

The GitHub Actions workflow doesn't run either test suite yet; it runs Trunk, the type check, and a build. See
[CI](CI). Before you open a pull request that touches pages or API routes, run `pnpm run test:e2e` yourself.
