# Editor setup: WebStorm

WebStorm 2025.1 and later support Nuxt 4, Vue 3, and Tailwind CSS v4 through bundled plugins, so you don't need extra
plugins.

## Open the project

1. Select **File** > **Open** and choose the `affirm` directory.
2. When WebStorm asks whether to trust the project, click **Trust Project**.
3. Go to **Settings** > **Plugins** > **Installed** and check that these bundled plugins are on:
   - Vue.js
   - JavaScript Debugger
   - Tailwind CSS
   - EditorConfig

## Optional plugins

| Plugin              | Purpose                                              |
| ------------------- | ---------------------------------------------------- |
| Catppuccin Theme    | Matches the app's Catppuccin Mocha palette           |
| .env files support  | Syntax highlighting for `.env` and `.dev.vars`       |
| Conventional Commit | Helps you write [conventional commits](Commit-Conventions) |

## ESLint

1. Go to **Settings** > **Languages & Frameworks** > **JavaScript** > **Code Quality Tools** > **ESLint**.
2. Select **Automatic ESLint configuration**. WebStorm finds the flat config in `eslint.config.mjs`.
3. Turn on **Run eslint --fix on save**.

## TypeScript

Go to **Settings** > **Languages & Frameworks** > **TypeScript** and check that the TypeScript version points at the
project's `node_modules/typescript`. WebStorm usually picks it up by itself.

## Node.js and pnpm

Go to **Settings** > **Languages & Frameworks** > **Node.js**:

- Set **Node interpreter** to the Node.js 26.10.0 that mise installs, at
  `~/.local/share/mise/installs/node/26.10.0/bin/node`.
- Set **Package manager** to `pnpm`.

> [!TIP]
> WebStorm understands Nuxt's auto-imports. If completion for composables such as `useFetch` stops working, select
> **File** > **Invalidate Caches**, then **Invalidate and Restart**.

## Related pages

- [Editor setup: VS Code](Editor-Setup-VS-Code)
- [Linting and formatting](Linting-and-Formatting)
