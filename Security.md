# Security

## Reporting a vulnerability

Email the details to l8npjhnpy@mozmail.com.

Nobody can stop you disclosing, and nobody wants to, but please allow some time for a fix before you go public. It's a
request, not a rule.

## Supported versions

Affirm has no releases yet.

## Security tooling in the repository

| Tool           | Where                         | What it does                                      |
| -------------- | ----------------------------- | ------------------------------------------------- |
| DevSkim        | GitHub Actions                | Scans the code and reports to GitHub code scanning |
| trufflehog     | Trunk                         | Looks for committed secrets                       |
| grype          | Trunk                         | Looks for vulnerable dependencies                 |
| checkov        | Trunk                         | Looks for infrastructure misconfigurations        |
| Dependabot     | GitHub                        | Opens daily dependency update PRs                 |
| `minimumReleaseAge` | `pnpm-workspace.yaml`    | Refuses package versions less than a week old     |
| Pinned actions | `.github/workflows/`          | Every GitHub Action is pinned to a commit SHA     |
| Signed commits | Your Git config               | See [Commit signing](Commit-Signing)              |

## Handling secrets

- Keep secrets in `.env`, which Git ignores, and in [tecapps/secrets](https://github.com/tecapps/secrets).
- Never replace the `.dev.vars` symlink with a real file.
- Set Worker secrets with `wrangler secret put`, never in a Wrangler config.

See [Environment variables](Environment-Variables) for the details.
