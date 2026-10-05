# Worktrunk

[Worktrunk](https://worktrunk.dev) (`wt`) manages Git worktrees by branch name instead of by path. A worktree is a
second checkout of the same repository in its own directory, so you can have several branches open at once. Its main
draw for Affirm is running several AI agents in parallel, each in its own worktree, so they can't trample each other's
changes.

Worktrunk is optional. This page matches Worktrunk 0.80.0; run `wt <command> --help` for the full reference, or read
the [source](https://github.com/max-sixty/worktrunk).

## Why bother

```bash
# Without Worktrunk
git worktree add -b feat ../repo.feat && cd ../repo.feat
# ... work ...
cd ../repo && git worktree remove ../repo.feat && git branch -d feat

# With Worktrunk
wt switch -c feat
# ... work ...
wt remove
```

## Install

```bash
# macOS or Linux, with Homebrew
brew install worktrunk && wt config shell install

# With Cargo
cargo install worktrunk && wt config shell install
```

`wt switch` needs the shell integration from `wt config shell install` to change your working directory.

## Configure it for Affirm

Two Affirm-specific rules apply.

**1. Point Worktrunk at `staging`.** Affirm's default branch on GitHub is `production`, so out of the box Worktrunk bases
new branches on `production`, `^` means `production`, and `wt list` counts commits against `production`. Fix that once
per clone:

```bash
wt config state default-branch set staging
```

Worktrunk stores the setting in the clone's local Git config, so it covers every worktree of that clone. Until you set
it, pass `-b staging` to `wt switch -c`.

**2. Don't use `wt merge`.** Rulesets protect `staging` and `production`, so changes reach them only through pull
requests. Push your branch and run `mise run pr` instead, then run `wt remove` once the PR has merged.

## Core commands

### `wt switch`

```bash
wt switch feature-auth          # Switch to an existing worktree
wt switch -c new-feature        # Create a branch and worktree
wt switch -c hotfix -b staging  # Create from a specific base
wt switch -                     # Previous worktree, like cd -
wt switch ^                     # Default branch
wt switch pr:123                # The branch of GitHub PR #123
wt switch                       # Interactive picker
```

| Flag                    | Description                                  |
| ----------------------- | -------------------------------------------- |
| `-c`, `--create`        | Create a new branch                          |
| `-b`, `--base <branch>` | Base branch, defaulting to the default branch |
| `-x`, `--execute <cmd>` | Program to run after switching               |
| `--branches`            | Include branches without worktrees in the picker |
| `--remotes`             | Include remote branches in the picker        |
| `-y`, `--yes`           | Skip approval prompts                        |
| `--no-cd`               | Stay in the current directory                |
| `--clobber`             | Remove stale paths at the target             |

These shortcuts work anywhere `wt switch` takes a branch, including `--base`:

| Shortcut | Meaning                    |
| -------- | -------------------------- |
| `^`      | Default branch             |
| `@`      | Current branch or worktree |
| `-`      | Previous worktree          |
| `pr:N`   | GitHub PR #N               |
| `mr:N`   | GitLab MR !N               |

### `wt list`

```bash
wt list              # Worktrees with status
wt list --full       # Adds CI status, and LLM summaries if enabled
wt list --branches   # Includes branches without worktrees
```

The table shows uncommitted changes, commits ahead of or behind the default branch, diff size, and the last commit.

### `wt remove`

```bash
wt remove                        # Remove the current worktree
wt remove feature-branch         # Remove a specific worktree
wt remove old-feat another       # Remove several
wt remove -D experimental        # Force-delete an unmerged branch
wt remove -f feature             # Remove a worktree with uncommitted changes
wt remove --no-delete-branch x   # Keep the branch
```

`wt remove` deletes the branch when merging it would add nothing to the default branch. That check copes with squash and
rebase merges, where the commits differ but the file changes match. In `wt list`, a dimmed row marked `_` or `⊂` is safe
to delete.

### `wt step`

`wt step` runs the stages of `wt merge` one at a time, plus a few utilities. These stages are safe to use in Affirm:

```bash
wt step commit         # Stage and commit, with an LLM-written message
wt step squash         # Squash the branch's commits into one
wt step rebase         # Rebase onto the target
wt step diff           # Show every change since branching
wt step copy-ignored   # Copy gitignored files, such as .env, between worktrees
wt step prune          # Remove merged worktrees
wt step for-each <cmd> # Run a command in every worktree
```

Avoid `wt step push`, which fast-forwards the target branch directly; the rulesets reject it anyway.

## Running AI agents in parallel

```bash
wt switch -c feature-auth -x claude -- 'Add authentication'
wt switch -c fix-pagination -x claude -- 'Fix the pagination bug'
```

`-x` runs a program in the new worktree and hands it the terminal. Anything after `--` goes to that program, so Claude
Code starts with your prompt. A shell alias saves typing:

```bash
alias wsc='wt switch --create -x claude'
wsc feature-auth -- 'Add OAuth2 login flow'
```

The Affirm workflow:

1. Start an agent with `wt switch -c feature -x claude -- 'task description'`.
2. Do something else, or start more agents.
3. Review the agent's work with `wt step diff`.
4. Push the branch and run `mise run pr`.
5. Run `wt remove` once the PR has merged.

Each worktree needs its own `.env`; `wt step copy-ignored` copies it across. If you run the dev server in several
worktrees, give each its own port. [Worktrunk hooks and config](Worktrunk-Hooks-and-Config#give-each-worktree-its-own-port)
shows how.

## LLM commit messages

Worktrunk can write commit messages from your diff with any LLM command-line tool:

```toml
# ~/.config/worktrunk/config.toml
[commit.generation]
command = "llm -m claude-sonnet-4-5"
```

`wt step commit` and `wt step squash` use it. Without a command configured, Worktrunk builds the message from the names
of the staged files. Check the result follows the [commit conventions](Commit-Conventions).

```bash
wt step commit --dry-run                   # Generate a message without committing
wt step commit --show-prompt | less        # Inspect the prompt
```

## Quick reference

```text
wt switch <branch>              Go to a worktree
wt switch -c <branch>           Create a branch and worktree
wt switch -c <branch> -x cmd    Create, then run a command
wt switch -                     Previous worktree
wt switch ^                     Default branch
wt switch pr:N                  GitHub PR
wt list                         List worktrees
wt list --full                  With CI status and summaries
wt remove                       Remove the current worktree
wt remove -f -D <branch>        Force-remove and delete the branch
wt step commit                  LLM-written commit
wt step squash                  Squash the branch
wt step diff                    Every change on the branch
wt step copy-ignored            Share .env and build caches
wt step prune                   Clean up merged worktrees
wt config show                  Show configuration
```

Hooks, template variables, and worktree paths are on [Worktrunk hooks and config](Worktrunk-Hooks-and-Config).
