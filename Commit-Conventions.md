# Commit conventions

Commit messages follow Angular-style [Conventional Commits](https://www.conventionalcommits.org), with the rules in
`.fastconventional.yaml`.

## Format

```plaintext
type(scope): short description in the imperative

Optional body explaining what changed and why.
```

For example:

```plaintext
feat(frontend): add login form
fix(backend): reject registration without a username
docs(docs): explain the D1 binding overrides
```

## Every commit needs a scope

| Scope      | Use it for                                          |
| ---------- | --------------------------------------------------- |
| `frontend` | Anything in `app/`                                  |
| `backend`  | Anything in `server/`                               |
| `bothends` | Changes that span `app/` and `server/`, or `shared/` |
| `ci`       | GitHub Actions, Dependabot, Workers Builds          |
| `docs`     | Documentation                                       |
| `ops`      | Tooling, config, deployment, dependencies           |
| `tests`    | Test code                                           |

## Types

Use the standard Angular types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, and
`revert`. The repository adds one custom type, `experiment`, for work you expect to throw away or revisit.

## Tools that help

- **WebStorm:** the Conventional Commit plugin. See [Editor setup: WebStorm](Editor-Setup-WebStorm).
- **Worktrunk:** `wt step commit` can write messages with an LLM. See [Worktrunk](Worktrunk#llm-commit-messages).

## Related pages

- [Commit signing](Commit-Signing)
- [Branching and pull requests](Branching-and-Pull-Requests)
