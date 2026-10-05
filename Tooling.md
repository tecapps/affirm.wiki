# Tooling

This page covers the tools that sit around the code: mise, pnpm, Node.js, and Trunk.

## mise

[mise](https://mise.jdx.dev) installs and pins the toolchain. The repository's `mise.toml` is the source of truth.

| Tool   | Version | Why                                       |
| ------ | ------- | ----------------------------------------- |
| pnpm   | 12.8.1  | Package manager                           |
| Node.js | 26.10.0 | Builds and tooling                       |
| Rust   | 1.96.0  | Held in reserve in case Affirm uses WebAssembly |

`mise.toml` also does the following:

- Loads `.env` into your environment (`env_file = ".env"`). See [Environment variables](Environment-Variables).
- Disables `aube`, `bun`, `npm`, and `yarn`, so nobody reaches for the wrong package manager.
- Defines two tasks: `mise run start` runs `pnpm run dev`, and `mise run pr` opens a draft pull request against
  `staging`.

You can edit `mise.toml`, but your changes apply to everyone.

### The other version files

`.node-version` and `.tool-versions` both pin Node.js 26.10.0. They exist mainly for Cloudflare Workers Builds, so treat
`mise.toml` as the authority and keep the three in step when you bump Node.

## pnpm

- `package.json` pins pnpm through `packageManager` and requires Node.js `^26.10.0` through `engines` and `devEngines`.
  With `devEngines`, pnpm downloads the right Node if yours doesn't match.
- `pnpm run <script>` runs a `package.json` script. `pnpm exec <binary>` runs a binary from `node_modules/.bin`, such as
  `pnpm exec wrangler --version`.

### `pnpm-workspace.yaml`

| Setting              | Value                                | Effect                                                    |
| -------------------- | ------------------------------------ | --------------------------------------------------------- |
| `minimumReleaseAge`  | `10080` (one week)                   | pnpm refuses package versions published less than a week ago |
| `allowBuilds`        | `esbuild`, `unrs-resolver`, `workerd` | Only these packages may run install scripts               |
| `autoInstallPeers`   | `true`                               | Peer dependencies install automatically                   |
| `childConcurrency`   | `16`                                 | Parallel install scripts                                  |

The release-age rule guards against compromised packages that get pulled within days. It also means a brand-new release
won't install until it's a week old, so don't fight it when `pnpm add` picks an older version.

## Trunk

[Trunk](https://docs.trunk.io) manages most of the linters and formatters. mise doesn't install it, because Trunk is a
_massive_ pain in the arse to manage that way. It comes in as the `@trunkio/launcher` dev dependency instead:

```bash
pnpm exec trunk check -a   # lint everything
pnpm exec trunk fmt -a     # format everything
```

If you'd rather have it on your `PATH`, follow the
[Trunk installation guide](https://docs.trunk.io/code-quality/overview/initialize-trunk).

Trunk also installs Git hooks. [Linting and formatting](Linting-and-Formatting) lists the linters and hooks.

## Worktrunk

Worktrunk (`wt`) is an optional tool for juggling Git worktrees, handy when you run several AI agents at once. It needs
some Affirm-specific setup; see [Worktrunk](Worktrunk).
