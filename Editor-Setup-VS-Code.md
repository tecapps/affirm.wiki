# Editor setup: VS Code

The `.vscode` directory holds the workspace's recommended extensions and a small `settings.json`. When VS Code prompts
you to install the recommended extensions on first open, say yes.

To find them later:

1. Open the **Extensions** view with `Ctrl+Shift+X`, or `Cmd+Shift+X` on macOS.
2. Type `@recommended` in the search box.
3. Install the ones you want from the _Workspace Recommendations_ list.

## Extensions you need

The workspace recommendations cover Vue - Official, Nuxtr, and Trunk. Add the other four yourself.

| Extension                 | ID                          | Purpose                                               |
| ------------------------- | --------------------------- | ----------------------------------------------------- |
| Vue - Official            | `vue.volar`                 | Vue 3 and Nuxt language support, template type checks |
| Nuxtr                     | `nuxtr.nuxtr-vscode`        | Nuxt file generators and other Nuxt tooling           |
| Trunk                     | `trunk.io`                  | Trunk's linters and formatters inside VS Code         |
| Tailwind CSS IntelliSense | `bradlc.vscode-tailwindcss` | Autocomplete for Tailwind utility classes             |
| ESLint                    | `dbaeumer.vscode-eslint`    | Linting integration                                   |
| Prettier                  | `esbenp.prettier-vscode`    | Code formatting                                       |
| EditorConfig              | `editorconfig.editorconfig` | Applies `.editorconfig`                               |

The workspace also recommends a handful of nice-to-haves, such as Nuxt MDC, Nuxt IntelliSense, Claude Code, Even Better
TOML, YAML, Dependi, and Version Lens. Add any others you find useful.

## Settings

The workspace `settings.json` only maps `wrangler.json` to JSON with comments. The committed Wrangler configs use the
`.jsonc` extension, which VS Code already treats as JSONC.

For format-on-save and ESLint fixes, add these to your own user settings:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "dbaeumer.vscode-eslint",
  "eslint.useFlatConfig": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "typescript.tsdk": "node_modules/typescript/lib",
  "files.associations": {
    "*.css": "tailwindcss"
  }
}
```

## Related pages

- [Editor setup: WebStorm](Editor-Setup-WebStorm)
- [Linting and formatting](Linting-and-Formatting)
