# Linting and formatting

[Trunk](https://docs.trunk.io) runs most of the linters and formatters, ESLint covers the Vue and TypeScript rules, and
`nuxt typecheck` checks types.

## Commands

| Command              | What it does                                         |
| -------------------- | ---------------------------------------------------- |
| `pnpm run lint:fix`  | ESLint and Trunk, applying fixes                     |
| `pnpm run format`    | Prettier, then Trunk's formatters                    |
| `pnpm run lint`      | ESLint, Trunk, and the type check, without fixes     |
| `pnpm run lint:types` | `nuxt typecheck`, which uses `vue-tsc` on `.ts` and `.vue` files |

`pnpm run format` rewrites files but doesn't stage them, so review the changes before you commit. TypeScript runs in
strict mode.

## Trunk

`.trunk/trunk.yaml` pins Trunk CLI 1.25.0 and enables these tools:

| Tool          | Checks                                         |
| ------------- | ---------------------------------------------- |
| ESLint        | JavaScript, TypeScript, and Vue                |
| oxlint        | Fast JavaScript and TypeScript linting         |
| Prettier      | Formatting                                     |
| oxfmt         | Formatting                                     |
| markdownlint  | Markdown                                       |
| yamllint      | YAML                                           |
| taplo         | TOML                                           |
| actionlint    | GitHub Actions workflows                       |
| shellcheck    | Shell scripts                                  |
| shfmt         | Shell formatting                               |
| checkov       | Infrastructure-as-code misconfigurations       |
| grype         | Vulnerable dependencies                        |
| trufflehog    | Committed secrets                              |
| oxipng        | PNG compression                                |
| git-diff-check | Whitespace errors and conflict markers        |
| trunk-toolbox | Trunk's own checks                             |

`pinact` and `osv-scanner` are disabled. Trunk ignores `env.d.ts` and `worker-configuration.d.ts` entirely.

Trunk carries its own Node 22, Python, and Go runtimes for its linters. They don't affect the app, which runs on the
Node 26 that mise installs.

### Git hooks

Trunk installs these hooks:

| Hook       | Action                                                   |
| ---------- | -------------------------------------------------------- |
| pre-commit | Formats staged files (`trunk-fmt-pre-commit`)            |
| pre-commit | Runs `pnpm install` to keep dependencies current         |
| pre-push   | Runs `trunk check` on the changes (`trunk-check-pre-push`) |

If a hook fails, fix the problem rather than skipping the hook. CI runs the same checks.

## ESLint

`eslint.config.mjs` extends the config that `@nuxt/eslint` generates in `.nuxt/`, and adds one rule:
`vue/html-self-closing` requires self-closing tags everywhere, including void elements such as `<input />`. Prettier
formats void elements that way, so the rule stops the two tools fighting.

## Editor integration

- **VS Code:** install the ESLint, Prettier, and Trunk extensions. See [Editor setup: VS Code](Editor-Setup-VS-Code).
- **WebStorm:** turn on automatic ESLint configuration and fix-on-save. See
  [Editor setup: WebStorm](Editor-Setup-WebStorm).
