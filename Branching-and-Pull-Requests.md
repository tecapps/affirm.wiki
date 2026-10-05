# Branching and pull requests

## The two protected branches

- **`staging`** is the integration branch. All feature work merges here first, and it deploys to the `affirm-staging`
  Worker.
- **`production`** is the live branch. It takes merges only from `staging`, and it deploys to the `affirm` Worker.

Rulesets protect both, so changes reach them only through pull requests. `production` is the default branch on GitHub,
but you never branch from it.

```mermaid
---
config:
  gitGraph:
    mainBranchName: production
---
gitGraph
    commit id: "initial"
    branch staging
    checkout staging
    commit id: "feature-merged"
    branch "username/feature"
    checkout "username/feature"
    commit id: "work-1"
    commit id: "work-2"
    checkout staging
    merge "username/feature" id: "PR merge"
    commit id: "more-work"
    checkout production
    merge staging id: "release"
```

## Your workflow

1. **Branch from `staging`**, named `username/purpose`, for example `synmux/fix-header`.

   ```bash
   git switch staging && git pull
   git switch -c synmux/fix-header
   ```

2. **Commit**, signing every commit and following the [commit conventions](Commit-Conventions).
3. **Push.** Each push uploads a preview version to the `affirm-staging` Worker, so you can try your change before it
   merges. The pull request shows each preview build as a check.
4. **Open a pull request against `staging`.** `mise run pr` opens a draft for you, filling the description from your
   commits:

   ```bash
   mise run pr   # gh pr create --fill-verbose --draft --base staging
   ```

5. **Mark it ready and get one approval.** syn ([@synmux](https://github.com/synmux)) tries to review every PR, but if
   syn isn't around, any other team member can approve it.
6. **Merge.** Workers Builds then applies the staging migrations and deploys the new `affirm-staging`.

## Approvals

| Target       | Approvals needed |
| ------------ | ---------------- |
| `staging`    | 1                |
| `production` | 2                |

A release is a pull request from `staging` into `production`.

## Checks on a pull request

- **ci**: Trunk, type check, and build. See [CI](CI).
- **devskim**: Microsoft DevSkim security scan.
- **Workers Builds**: the preview build for the branch.

## Previews and migrations

A preview runs your code against the staging database as it stands, without applying your migrations. If your branch
changes the schema, expect the preview to break on the new columns until the branch merges into `staging`. See
[Database migrations](Database-Migrations#rules).

## Dependabot

Dependabot opens grouped pull requests against `staging` every day, one for npm packages and one for GitHub Actions.
Review them like any other PR. pnpm's one-week minimum release age means the versions they propose have been public for
at least a week before you can install them.

## Related pages

- [Commit conventions](Commit-Conventions)
- [Commit signing](Commit-Signing)
- [Deployment](Deployment)
- [Worktrunk](Worktrunk), if you juggle several branches at once
